---
title: Running DeepSeek Harness with a Local Qwen Model on a Mac
date: 2026-11-30 22:00:00 -0500
categories: [AI, Local LLM]
tags: [deepseek-harness, qwen, llama.cpp, gguf, macos]
pin: true
mermaid: true
description: A step-by-step guide to pointing DeepSeek Harness (dsh) at a GGUF model served by llama.cpp, plus the errors I hit along the way and how I fixed them.
---

*A step-by-step guide to pointing DeepSeek Harness (`dsh`) at a GGUF model served by llama.cpp, plus the errors I hit along the way and how I fixed them.*

---

## Why do this?

[DeepSeek Harness](https://github.com/deepseek-ai/deepseek-harness) is an open-source agent harness with a web UI. Out of the box it talks to the DeepSeek API, but it can use any **OpenAI-compatible endpoint**. That means you can run a model entirely on your own machine:

- No API key or per-token cost
- Your prompts and code never leave your laptop
- Works where corporate proxies block cloud model downloads or APIs (as long as you already have the model file)

**Harness vs runtime: quick terms**

| Piece | What it is | Role here |
|---|---|---|
| **llama.cpp** (`llama-server`) | Inference engine / model server | Loads the GGUF file and serves an OpenAI-style API |
| **Ollama** | Friendly wrapper around llama.cpp | An alternative runtime (not used here) |
| **DeepSeek Harness** | Agent harness + web UI | Sends agent prompts to whatever model you configure |

Ollama is **not** a harness. It's a runtime, just like `llama-server`.

## Architecture

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph S1["STAGE 1 : Model file"]
        direction TB
        A1["`**GGUF weights**
27B Qwen, Q4_K_M`"]
        A2["`**Split files**
00001-of-00002 + 00002`"]
        A1 --> A2
    end
    subgraph S2["STAGE 2 : Runtime"]
        direction TB
        B1["`**llama-server**
Metal GPU offload`"]
        B2["`**OpenAI API**
port 8080, /v1`"]
        B1 --> B2
    end
    subgraph S3["STAGE 3 : Harness"]
        direction TB
        C1["`**llm-pi-ai plugin**
OpenAI protocol`"]
        C2["`**Default model**
local-qwen route`"]
        C1 --> C2
    end
    subgraph S4["STAGE 4 : You"]
        direction TB
        D1["`**dsh web UI**
127.0.0.1:3080`"]
        D2["`**Chat / agent**
runs fully local`"]
        D1 --> D2
    end
    S1 --> S2
    S2 --> S3
    S3 --> S4

    classDef input fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef model fill:#eceff1,stroke:#455a64,color:#263238
    classDef harness fill:#fff3e0,stroke:#e65100,color:#bf360c
    classDef user fill:#e8f5e9,stroke:#2e7d32,color:#1b5e20
    class A1,A2 input
    class B1,B2 model
    class C1,C2 harness
    class D1,D2 user
    style S1 stroke:#1565c0
    style S2 stroke:#455a64
    style S3 stroke:#e65100
    style S4 stroke:#2e7d32
```

## What I used

- macOS on Apple Silicon, **48 GB RAM**
- A **27B Qwen** model in GGUF format, Q4_K_M quantization (~16.5 GB, split into 2 files). I already had it locally from Docker Model Runner.
- `llama.cpp` installed with Homebrew
- Node.js (for `npx`)

---

## Step 1: Install the tools

```bash
brew install llama.cpp      # provides llama-server
brew install node           # provides npx
npm install -g @deepseek-ai/dsh   # optional; npx also works
```

Check:

```bash
which llama-server
npx @deepseek-ai/dsh --help
```

## Step 2: Locate your GGUF model

Any GGUF works. If the model is split (`model-00001-of-00002.gguf`, `model-00002-of-00002.gguf`), keep both files in the same folder and **point llama-server at the first one**. It loads the rest automatically.

> **Tip:** Docker Model Runner keeps pulled models under `~/.docker/models/bundles/sha256/<digest>/model/`. You can serve those files directly with llama.cpp.

For the rest of this guide:

```bash
export MODEL=~/models/qwen-27b/model-00001-of-00002.gguf
```

## Step 3: Start the model server

```bash
llama-server \
  --model "$MODEL" \
  --host 127.0.0.1 \
  --port 8080 \
  --ctx-size 16384 \
  --n-predict 131072 \
  --parallel 1 \
  --n-gpu-layers 999 \
  --flash-attn on
```

| Flag | Why |
|---|---|
| `--n-gpu-layers 999` | Offload everything to the Apple GPU (Metal). **Without this the model is unusably slow.** |
| `--n-predict 131072` | Server-side output cap; matches the harness `maxOutputTokens` so the server never truncates first |
| `--ctx-size 16384` | The harness's agent prompt alone is ~11K tokens, so 8K is too small |
| `--parallel 1` | One slot gets the full context and **reuses the cached prompt** between turns |
| `--flash-attn on` | Faster attention, lower memory |
| `--host 127.0.0.1` | Only reachable from your machine |

Wait until it's ready, then smoke-test it:

```bash
curl -s http://127.0.0.1:8080/health
# {"status":"ok"}

curl -s http://127.0.0.1:8080/v1/chat/completions \
  -H "Content-Type: application/json" \
  -d '{"messages":[{"role":"user","content":"2+2="}],"max_tokens":20}'
```

You should get `"content": "4"`.

## Step 4: Find the harness config file

The one that matters is the **profile patch file**, not a `cordis.yml` in your project folder:

```text
~/.dsh/profiles/web/cordis.patch.yml
```

Run `npx @deepseek-ai/dsh web` once and the harness creates it. (`~/.dsh/cordis.patch.yml` applies to all profiles, but the UI can't edit it.)

> **Gotcha #1:** I first put my config in a `cordis.yml` in my working directory. The harness ignored it, so the model never appeared in the UI.

## Step 5: Add the local provider

Append this to `~/.dsh/profiles/web/cordis.patch.yml` and keep the existing entries:

```yaml
# Local Qwen served by llama.cpp
- id: llm-pi-ai
  config:
    providers:
      local-qwen:
        displayName: Local Qwen 27B
        apiKeyEnv: LOCAL_MODEL_KEY
        api: openai-completions
        baseURL: http://127.0.0.1:8080/v1
        models:
          - id: qwen-27b-local
            displayName: Qwen 27B Q4_K_M (Local)
            contextWindow: 524288
            maxOutputTokens: 131072
            reasoningEfforts: false
            compat:
              chatTemplateKwargs:
                enable_thinking: false

# Make it the default model
- id: agent-default-model
  config:
    provider: local-qwen
    model: qwen-27b-local
```

What each part does:

- **`api: openai-completions`**: llama-server speaks the OpenAI Chat Completions protocol
- **`apiKeyEnv`**: required even for a keyless local server, so use a dummy value
- **`contextWindow` / `maxOutputTokens`**: what the harness *thinks* the model can handle. The harness also reserves a large amount of headroom for context compaction (64K tokens), so small values here get rejected (see the troubleshooting section)
- **`reasoningEfforts: false`**: tells the harness this is a non-reasoning model
- **`chatTemplateKwargs.enable_thinking: false`**: turns off Qwen's "thinking" mode in the chat template

> You can also add the provider in the UI under **Settings → Models → Add model provider → Custom model API**. It writes to the same file.

## Step 6: Start the harness

```bash
export LOCAL_MODEL_KEY=not-needed
npx @deepseek-ai/dsh web
```

It prints a URL with a one-time token:

```text
dsh web: http://127.0.0.1:3080/?token=<random-token>
```

The token changes on every restart, so always use the latest one.

## Step 7: Select the model and test

1. Open the URL
2. Pick **Qwen 27B Q4_K_M (Local)** in the model selector
3. Ask `What is 2+2?`

The first message takes the longest because the model has to read the ~11K-token agent prompt. Later turns reuse the cached prompt and are faster.

---

## Troubleshooting: every error I hit

### 1. Model not visible in the UI
**Cause:** Config was in the wrong file.
**Fix:** Use `~/.dsh/profiles/web/cordis.patch.yml` (Step 4) and restart `dsh web`.

### 2. `compaction failed ... reserves 0 completion tokens and 65536 headroom tokens of its 32768-token context window`
**Cause:** The harness reserves 64K tokens of headroom for context compaction. A `contextWindow` of 32K or less leaves no budget.
**Fix:** Raise `contextWindow` (and `maxOutputTokens`) well above 65,536. I ended up with `524288` / `131072`.

### 3. `sets compat "headroomTokens", which no wire protocol declares`
**Cause:** I invented a `compat` key that doesn't exist. Only documented switches are allowed (`maxTokensField`, `thinkingFormat`, `chatTemplateKwargs`, …).
**Fix:** Remove unknown keys. The error message lists every valid one.

### 4. `reasoningEfforts offers no level beyond "off"`
**Cause:** `reasoningEfforts: { off: }` isn't valid by itself.
**Fix:** For a non-reasoning setup use `reasoningEfforts: false`.

### 5. `Compute error.` (HTTP 500 from llama-server)
**Cause:** I started the server with a larger context than the machine could handle reliably.
**Fix:** Restart with a smaller `--ctx-size` (16K worked for me on 48 GB).

### 6. `request (10963 tokens) exceeds the available context size (8192 tokens)`
**Cause:** The harness agent prompt is ~11K tokens, and the server had only 8K.
**Fix:** `--ctx-size 16384` or higher on **llama-server**. This is the server's real limit, separate from the harness `contextWindow`.

### 7. `503 Loading model`
**Cause:** I sent a request before llama-server finished loading.
**Fix:** Wait for `curl http://127.0.0.1:8080/health` to return `{"status":"ok"}`.

### 8. Extremely slow (minutes per reply) / `Output token limit reached`
**Causes:**
- One run had `--n-gpu-layers 0`, which means CPU only
- Qwen's thinking mode can spend thousands of tokens reasoning before it answers. At ~12 tokens/s that takes minutes and can use up the output budget.

**Fix:** `--n-gpu-layers 999`, `enable_thinking: false`, `reasoningEfforts: false`, and larger `maxOutputTokens`.

---

## Performance I measured (27B Q4_K_M, 48 GB Apple Silicon, Metal)

| Stage | Speed |
|---|---|
| Prompt processing | ~117 tokens/s |
| Generation | ~12 tokens/s |
| First reply in a new chat (~11K-token agent prompt) | ~1.5 min |

```mermaid
xychart-beta
    title "Throughput, 27B Q4_K_M on Apple Silicon (tokens/s)"
    x-axis ["Prompt processing", "Generation"]
    y-axis "tokens per second" 0 --> 130
    bar [117, 12]
```

**Takeaway:** A 27B dense model works for a local agent, but it's slow. For a snappier experience, use a smaller model (e.g., 7–8B). The same config works; just change the model file and IDs.

## A caveat about the context numbers

The harness `contextWindow: 524288` is a budget that satisfies the harness's compaction math. The **real** limit is `--ctx-size` on llama-server (16,384 in my setup), and the model's training context is 262,144. If a long conversation outgrows the server's context, you'll see error #6 again. Then raise `--ctx-size` as far as your RAM allows.

## Quick reference

```bash
# 1. Start the model server
llama-server --model "$MODEL" --host 127.0.0.1 --port 8080 \
  --ctx-size 16384 --n-predict 131072 --parallel 1 --n-gpu-layers 999 --flash-attn on

# 2. Start the harness
export LOCAL_MODEL_KEY=not-needed
npx @deepseek-ai/dsh web

# Stop everything
pkill -f "dsh web"
pkill -f llama-server
```

---

*Written 2026-11-30. DeepSeek Harness is in developer preview, so config keys may change between releases.*
