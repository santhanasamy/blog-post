---
title: "LangChain LCEL: How Values Flow Through a Chain"
date: 2026-12-02 18:45:00 -0500
categories: [AI, LangChain]
tags: [langchain, lcel, runnables, python, llm]
mermaid: true
description: While learning LangChain I kept tripping over one question, what value does each step of an LCEL chain actually receive? This post traces the data through every common pattern, with runnable examples.
---

*While learning LangChain I ran into the LangChain Expression Language (LCEL) and kept getting stuck on one question: **what value does each step of the chain actually receive?** This post walks through the common LCEL patterns and shows exactly what goes in and what comes out at each step.*

---

## The one rule to remember

LCEL builds pipelines out of **Runnables**: prompts, models, parsers, functions, and whole chains. Anything with `.invoke()` is a Runnable. The `|` operator joins them:

> **The output of the left side becomes the input of the right side.**

Everything else in this post comes from that rule, plus one more: **a dict of Runnables runs every value on the same input.**

## Setup used in every example

All examples share this setup. I use `FakeListChatModel` so you can run the code with no API key. Swap in `ChatOpenAI`, `ChatAnthropic`, or any other chat model for real output.

```python
# pip install langchain-core
from operator import itemgetter

from langchain_core.language_models import FakeListChatModel
from langchain_core.output_parsers import StrOutputParser
from langchain_core.prompts import PromptTemplate
from langchain_core.runnables import (
    RunnableLambda,
    RunnableParallel,
    RunnablePassthrough,
)

llm = FakeListChatModel(responses=["1. Solar roads\n2. Solar paint"] * 20)
parser = StrOutputParser()

idea_prompt = PromptTemplate.from_template("Generate 2 ideas about: {topic}")
summary_prompt = PromptTemplate.from_template("Summarize for a beginner: {ideas}")
preamble_prompt = PromptTemplate.from_template("Start with '{preamble}', then: {summary}")

idea_chain = idea_prompt | llm | parser          # needs {topic}
summary_chain = summary_prompt | llm | parser    # needs {ideas}
preamble_chain = preamble_prompt | llm | parser  # needs {preamble} and {summary}
```

> The imports come from `langchain_core`. Older tutorials use `langchain.prompts` and `langchain.schema.*`, which are deprecated or gone in current releases.
{: .prompt-info }

---

## 1. Simple sequential chain

The most basic pattern. Each step changes the data and passes it on.

```python
chain = idea_prompt | llm | parser
chain.invoke({"topic": "solar energy"})
# '1. Solar roads\n2. Solar paint'
```

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph S1["INPUT"]
        direction TB
        A1["`**dict**
{topic: 'solar energy'}`"]
    end
    subgraph S2["idea_prompt"]
        direction TB
        B1["`**PromptValue**
the filled-in prompt`"]
    end
    subgraph S3["llm"]
        direction TB
        C1["`**AIMessage**
content = '1. Solar roads...'`"]
    end
    subgraph S4["parser"]
        direction TB
        D1["`**str**
'1. Solar roads...'`"]
    end
    S1 --> S2 --> S3 --> S4

    classDef inp fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef mid fill:#eceff1,stroke:#546e7a,color:#263238
    classDef out fill:#fff3e0,stroke:#ef6c00,color:#e65100
    class A1 inp
    class B1,C1 mid
    class D1 out
    style S1 fill:#f5faff,stroke:#1565c0,color:#0d47a1
    style S2 fill:#f7f9fa,stroke:#546e7a,color:#263238
    style S3 fill:#f7f9fa,stroke:#546e7a,color:#263238
    style S4 fill:#fffaf2,stroke:#ef6c00,color:#e65100
```

| Step | Receives | Produces |
|------|----------|----------|
| `idea_prompt` | `{"topic": "solar energy"}` | `StringPromptValue` (the filled-in prompt) |
| `llm` | the prompt value | `AIMessage` |
| `parser` | `AIMessage` | plain `str` |

**Rule:** every `|` is a handoff, and the type can change at each one: dict → prompt value → AIMessage → string.

---

## 2. RunnablePassthrough

`RunnablePassthrough()` forwards its input **unchanged**. It doesn't filter, pick, or transform anything.

```python
RunnablePassthrough().invoke({"topic": "solar", "level": "beginner"})
# {'topic': 'solar', 'level': 'beginner'}   <- the entire dict
```

### The common misconception

It's tempting to read `{"topic": RunnablePassthrough()}` as "pass through the `topic` key". That's not what it does:

```python
RunnableParallel(topic=RunnablePassthrough()).invoke(
    {"topic": "solar", "level": "beginner"}
)
# {'topic': {'topic': 'solar', 'level': 'beginner'}}   <- the WHOLE input, nested
```

`RunnablePassthrough` **has no idea which key it's assigned to**. It gets the full input and returns it as-is.

---

## 3. Parallel dict (RunnableParallel)

A dict whose values are Runnables creates a **fan-out**. Every branch gets the **same full input**, and the result is a new dict with one key per branch.

```python
parallel = RunnableParallel(
    ideas=idea_chain,
    original=RunnablePassthrough(),
)
parallel.invoke({"topic": "solar energy"})
# {'ideas': '1. Solar roads\n2. Solar paint',
#  'original': {'topic': 'solar energy'}}
```

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph S1["INPUT"]
        direction TB
        A1["`**dict**
{topic: 'solar energy'}`"]
    end
    subgraph S2["FAN OUT : same input to every branch"]
        direction TB
        B1["`**ideas**
idea_chain reads {topic}`"]
        B2["`**original**
Passthrough()
returns whole input`"]
    end
    subgraph S3["MERGED OUTPUT"]
        direction TB
        C1["`**ideas**
'1. Solar roads...'`"]
        C2["`**original**
{topic: 'solar energy'}`"]
    end
    S1 --> S2 --> S3

    classDef inp fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef mid fill:#eceff1,stroke:#546e7a,color:#263238
    classDef out fill:#fff3e0,stroke:#ef6c00,color:#e65100
    class A1 inp
    class B1,B2 mid
    class C1,C2 out
    style S1 fill:#f5faff,stroke:#1565c0,color:#0d47a1
    style S2 fill:#f7f9fa,stroke:#546e7a,color:#263238
    style S3 fill:#fffaf2,stroke:#ef6c00,color:#e65100
```

| Branch | Receives | Produces |
|--------|----------|----------|
| `ideas` → `idea_chain` | `{"topic": "solar energy"}` | `"1. Solar roads\n2. Solar paint"` |
| `original` → `RunnablePassthrough()` | `{"topic": "solar energy"}` | `{"topic": "solar energy"}` |

**Key insight:** each branch gets the **full input**, not the value whose key matches its name.

> **Plain dict or `RunnableParallel`?** Inside a chain (`{...} | next_step` or `prev_step | {...}`), LCEL turns a plain dict into a `RunnableParallel` for you. On its own, a plain dict is just a Python dict: `{"ideas": idea_chain}.invoke(...)` raises `AttributeError: 'dict' object has no attribute 'invoke'`. Use `RunnableParallel(...)` when the dict stands alone.
{: .prompt-tip }

---

## 4. Extracting specific keys

To give a branch **just one value** from the input, extract it. These three are equivalent:

```python
input_data = {"topic": "solar", "level": "beginner"}

lambda x: x["topic"]                   # 1. bare lambda
itemgetter("topic")                    # 2. operator.itemgetter
RunnableLambda(lambda x: x["topic"])   # 3. explicit RunnableLambda
# each one returns 'solar'
```

| Method | Best for |
|--------|----------|
| `lambda x: x["key"]` | short extractions or small transforms |
| `itemgetter("key")` | a clean, readable single-key lookup |
| `RunnableLambda(fn)` | named functions, complex logic, or a standalone Runnable you can `.invoke()` |

**Auto-wrapping:** inside a parallel dict or next to `|`, LCEL wraps bare callables (lambdas, functions, `itemgetter`) in `RunnableLambda` for you.

### A correct parallel dict with extraction

```python
parallel = RunnableParallel(
    ideas=idea_chain,
    topic=lambda x: x["topic"],   # just the string
    level=itemgetter("level"),    # just the string
)
parallel.invoke({"topic": "solar", "level": "beginner"})
# {'ideas': '1. Solar roads\n2. Solar paint', 'topic': 'solar', 'level': 'beginner'}
```

Compare this with section 2: `topic` now holds `'solar'`, not the whole dict.

---

## 5. RunnablePassthrough.assign()

`.assign()` runs a Runnable and **adds** its result as a new key, keeping all the existing keys.

```python
chain = RunnablePassthrough.assign(ideas=idea_chain)
chain.invoke({"topic": "solar", "level": "beginner"})
# {'topic': 'solar', 'level': 'beginner', 'ideas': '1. Solar roads\n2. Solar paint'}
```

| Step | Keys in | Keys out |
|------|---------|----------|
| `.assign(ideas=idea_chain)` | `topic`, `level` | `topic`, `level`, **`ideas`** |

### Chaining multiple assigns

This is often the cleanest way to build a multi-step chain. Each step adds one key, and later steps can read every key added before them.

```python
chain = (
    RunnablePassthrough.assign(ideas=idea_chain)        # adds "ideas"
    | RunnablePassthrough.assign(summary=summary_chain)  # adds "summary"
    | preamble_chain                                     # reads {preamble} and {summary}
)
chain.invoke({"topic": "solar", "preamble": "Hey!"})
```

| After step | Keys in the dict |
|------------|------------------|
| Input | `topic`, `preamble` |
| assign 1 | `topic`, `preamble`, `ideas` |
| assign 2 | `topic`, `preamble`, `ideas`, `summary` |
| `preamble_chain` | reads `preamble` and `summary` |

Extra keys aren't a problem: a `PromptTemplate` uses the variables it needs and ignores the rest.

---

## 6. Multi-step chain with reshaping, and the `dict | dict` trap

The real-world pattern is: fan out, reshape the intermediate result, then feed it to the next chain. The obvious way to write it fails:

```python
# THIS FAILS
sequential_chain = {
    "ideas": idea_chain,
    "preamble": lambda x: x["preamble"],
} | {
    "summary": summary_chain,              # needs {ideas}
    "preamble": lambda x: x["preamble"],
} | preamble_chain

sequential_chain.invoke({"topic": "solar", "preamble": "Hey!"})
# KeyError: Input to PromptTemplate is missing variables {'ideas'}.
#           Expected: ['ideas'] Received: ['topic', 'preamble']
```

### Why it fails

It looks like LangChain is checking `summary_prompt` against the chain's original input. It isn't. **Python runs first.**

Since Python 3.9, `dict | dict` is the built-in **dict merge**. Python evaluates left to right, so the first `|` sits between two plain dicts and merges them before LCEL gets involved:

```python
merged = {"ideas": ..., "preamble": ...} | {"summary": ..., "preamble": ...}
type(merged)    # dict
merged.keys()   # ideas, preamble, summary   <- ONE dict, not two steps
```

Only the second `|` (dict `|` Runnable) is LCEL. So the chain you actually built is **one** parallel step, and every branch gets the original input `{topic, preamble}`. `summary_chain` runs next to `idea_chain` instead of after it, so `{ideas}` doesn't exist yet. That's exactly what the error says: `Received: ['topic', 'preamble']`.

> **Rule:** in a `|` chain, at least one side of every `|` must be a Runnable. Two plain dicts next to each other merge silently.
{: .prompt-warning }

### Fix A: make the first step a Runnable (recommended)

Wrap the first dict in `RunnableParallel`. Now each `|` has a Runnable on one side, and LCEL turns the second dict into its own step.

```python
sequential_chain = (
    RunnableParallel(ideas=idea_chain, preamble=itemgetter("preamble"))
    | {"summary": summary_chain, "preamble": itemgetter("preamble")}
    | preamble_chain
)
sequential_chain.invoke({"topic": "solar", "preamble": "Hey!"})   # works
```

### Fix B: reshape inside a RunnableLambda

A `RunnableLambda` also breaks up the `dict | dict`, and it lets you control exactly what each inner chain receives:

```python
sequential_chain = {
    "ideas": idea_chain,
    "preamble": lambda x: x["preamble"],
} | RunnableLambda(lambda x: {
    "summary": summary_chain.invoke({"ideas": x["ideas"]}),
    "preamble": x["preamble"],
}) | preamble_chain
```

This works, but calling `.invoke()` inside a lambda hides the inner chain from LangChain's tracing, streaming, and batching. Use Fix A or the `.assign()` chain from section 5 when you can.

### How the data flows once it's fixed

```mermaid
%%{init: {"htmlLabels": false, "flowchart": {"htmlLabels": false}}}%%
flowchart LR
    subgraph S1["INPUT"]
        direction TB
        A1["`**topic**
'solar'`"]
        A2["`**preamble**
'Hey!'`"]
    end
    subgraph S2["STEP 1 : RunnableParallel"]
        direction TB
        B1["`**ideas**
idea_chain reads {topic}`"]
        B2["`**preamble**
extracted with itemgetter`"]
    end
    subgraph S3["STEP 2 : Reshape"]
        direction TB
        C1["`**summary**
summary_chain reads {ideas}`"]
        C2["`**preamble**
passed along`"]
    end
    subgraph S4["STEP 3 : preamble_chain"]
        direction TB
        D1["`**prompt**
reads {preamble} + {summary}`"]
        D2["`**llm + parser**
final string`"]
        D1 --> D2
    end
    S1 --> S2 --> S3 --> S4

    classDef inp fill:#e3f2fd,stroke:#1565c0,color:#0d47a1
    classDef mid fill:#eceff1,stroke:#546e7a,color:#263238
    classDef out fill:#fff3e0,stroke:#ef6c00,color:#e65100
    class A1,A2 inp
    class B1,B2,C1,C2 mid
    class D1,D2 out
    style S1 fill:#f5faff,stroke:#1565c0,color:#0d47a1
    style S2 fill:#f7f9fa,stroke:#546e7a,color:#263238
    style S3 fill:#f7f9fa,stroke:#546e7a,color:#263238
    style S4 fill:#fffaf2,stroke:#ef6c00,color:#e65100
```

| Step | Input | Output |
|------|-------|--------|
| 1. Parallel | `{"topic": "solar", "preamble": "Hey!"}` | `{"ideas": "1. Solar roads...", "preamble": "Hey!"}` |
| 2. Reshape | `{"ideas": "...", "preamble": "Hey!"}` | `{"summary": "...", "preamble": "Hey!"}` |
| 3. `preamble_chain` | `{"summary": "...", "preamble": "Hey!"}` | `"Hey! ..."` (final string) |

---

## 7. Gotchas and rules

**Rule 1: prompt variables must exist.** If a `PromptTemplate` needs `{ideas}`, its input dict must have an `"ideas"` key, or you get `KeyError: Input to PromptTemplate is missing variables`. Extra keys are ignored.

**Rule 2: never put two plain dicts next to each other.** `{...} | {...}` is a Python dict merge, not two LCEL steps. Wrap one side in `RunnableParallel`.

**Rule 3: RunnablePassthrough passes everything.**

| You write | You might expect | What actually happens |
|-----------|------------------|-----------------------|
| `"topic": RunnablePassthrough()` | just the topic string | the **entire input dict** |
| `"topic": itemgetter("topic")` | just the topic string | ✅ just the topic string |

**Rule 4: a standalone plain dict isn't a Runnable.** It only becomes a `RunnableParallel` inside a `|` chain. Use `RunnableParallel(...)` when you call `.invoke()` on it directly.

**Rule 5: auto-wrapping.** Inside a parallel dict or next to `|`, bare callables become `RunnableLambda`. Write `RunnableLambda(...)` yourself only for a standalone Runnable or for clarity.

### When to use what

| Need | Use |
|------|-----|
| Pass the entire input on unchanged | `RunnablePassthrough()` |
| Pick one key | `itemgetter("key")` or `lambda x: x["key"]` |
| Transform data between steps | `RunnableLambda(fn)` or a bare `lambda` |
| Add a computed key and keep the rest | `RunnablePassthrough.assign(new_key=chain)` |
| Run several things on the same input | `RunnableParallel(a=..., b=...)` |

---

## Cheat sheet

```python
prompt | llm | parser                   # sequential: dict -> PromptValue -> AIMessage -> str
RunnableParallel(a=chain1, b=chain2)    # parallel: same input to every branch, results in a dict
{"a": chain1} | next_step               # a dict next to a Runnable is auto-converted to RunnableParallel
{"a": ...} | {"b": ...}                 # TRAP: Python dict merge, not two steps
itemgetter("key")                       # extract one value from the input dict
lambda x: x["key"]                      # same, as a lambda
RunnablePassthrough()                   # forward the ENTIRE input as-is
RunnablePassthrough.assign(k=chain)     # keep the input and add key k
RunnableLambda(fn)                      # any custom reshaping between steps
```

If you remember just one thing: **each step gets the full output of the step before it, and Python's own `|` runs before LCEL's.** Once that clicked for me, most of my "missing variables" errors made sense.
