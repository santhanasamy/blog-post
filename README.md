# Santhanasamy's Engineering Notebook

[![Pages deploy](https://github.com/santhanasamy/blog-post/actions/workflows/pages-deploy.yml/badge.svg)](https://github.com/santhanasamy/blog-post/actions/workflows/pages-deploy.yml)

Source for my personal tech blog: **<https://santhanasamy.github.io/blog-post/>**

I'm a mobile software engineer and architect. This blog is where I write down practical, step-by-step guides on things I've set up or figured out, including the errors I hit along the way and how I fixed them, so others can skip the trial and error.

## What I write about

- **Mobile engineering:** app architecture, performance and stability on iOS and Android
- **Agentic AI:** AI agents, tool integrations, Claude Code, Agent Skills and MCP
- **LLM frameworks:** LangChain and LCEL, with runnable examples
- **Local and private AI:** running open models (GGUF, llama.cpp) on my own hardware
- **Developer productivity:** automation and tooling that remove day-to-day friction

## How the site works

- Built with [Jekyll](https://jekyllrb.com/) and the [Chirpy][chirpy] theme (installed as a gem, no local layout overrides).
- Posts live in `_posts/` as Markdown named `YYYY-MM-DD-slug.md`. Sidebar pages live in `_tabs/`.
- Every push to `main` runs `.github/workflows/pages-deploy.yml`: build, check internal links with `htmlproofer`, then deploy to GitHub Pages.
- Mermaid diagrams (`mermaid: true` in front matter) are drawn in the browser. Comments use [giscus](https://giscus.app/), backed by this repo's GitHub Discussions.

## Writing a new post

1. Add `_posts/YYYY-MM-DD-my-post.md` with front matter:

   ```yaml
   ---
   title: My Post Title
   date: 2026-12-02 18:00:00 -0500
   categories: [AI, LangChain]
   tags: [langchain, python]
   mermaid: true        # only if the post has Mermaid diagrams
   description: One-line summary used for SEO and the post preview.
   ---
   ```

2. Preview locally with `bash tools/run.sh` and open <http://127.0.0.1:4000/blog-post/>.
3. Run `bash tools/test.sh` for a production build and link check (the same check CI runs).
4. Commit and push to `main`. The site updates in a few minutes.

## Local Dev Container (behind a corporate proxy)

This repo's `.devcontainer/devcontainer.json` is adjusted to work on a corporate network where a proxy inspects (re-signs) TLS traffic and blocks some downloads.

| Problem | Cause | Fix in `devcontainer.json` |
| --- | --- | --- |
| `Bundler::Fetcher::CertificateFailureError` for rubygems.org | The corporate proxy re-signs HTTPS traffic; the container doesn't trust its root CA | `onCreateCommand` installs `certs/proxy-root.pem` into the system CA store; `SSL_CERT_FILE` and `NODE_EXTRA_CA_CERTS` point Ruby and npm at it |
| `Bundler::PermissionError` writing to `/usr/local/bundle/cache` | The `jekyll:2-bullseye` image has a root-owned gem directory | Use the `jekyll:2-bookworm` image |
| `403 Forbidden` / `SSL_read: unexpected eof` for `*-aarch64-linux-gnu.gem` | The corporate proxy is blocking prebuilt native gems (restricted file type) | `BUNDLE_FORCE_RUBY_PLATFORM=true` installs source gems and compiles them locally |

### Getting started

1. Export your proxy's root CA from the macOS keychain (skip if `certs/proxy-root.pem` already exists):

   ```shell
   mkdir -p certs
   security find-certificate -c "<Proxy Root CA name>" -p /Library/Keychains/System.keychain > certs/proxy-root.pem
   ```

2. In VS Code, run **Dev Containers: Rebuild Container**. A plain reopen is not enough, because `onCreateCommand` only runs when the container is created.
3. Start the site with `bash tools/run.sh` and open <http://127.0.0.1:4000>.

> **Notes**
>
> - The first `bundle install` is slower because native gems (e.g. `google-protobuf`, `sass-embedded`) are compiled from source.
> - On a network without the proxy, you can remove `BUNDLE_FORCE_RUBY_PLATFORM` for faster installs. The CA step is harmless to keep.
> - The proper long-term fix is asking your IT/security team to allow `rubygems.org/gems/*` downloads.

## Credits and license

The site is built on the [Chirpy][chirpy] Jekyll theme by Cotes Chung. The theme and starter files are published under the [MIT][mit] License. Blog post content is my own.

[chirpy]: https://github.com/cotes2020/jekyll-theme-chirpy/
[mit]: https://github.com/cotes2020/chirpy-starter/blob/master/LICENSE
