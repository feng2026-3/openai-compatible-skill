<h1 align="center">🔌 openai-compatible-skill</h1>

<p align="center">
  <b>One agent skill for the OpenAI API — and <i>every</i> endpoint that speaks its language.</b><br>
  Point the official OpenAI SDK at OpenAI, Azure, a local model, or any gateway by changing one line: <code>base_url</code>.
</p>

<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-Apache--2.0-blue.svg">
  <img alt="Skill" src="https://img.shields.io/badge/type-agent%20skill-8A2BE2">
  <img alt="Languages" src="https://img.shields.io/badge/languages-8-brightgreen">
  <img alt="Endpoints" src="https://img.shields.io/badge/endpoints-any%20OpenAI--compatible-orange">
</p>

---

## The one idea

Every OpenAI SDK talks to `https://api.openai.com/v1` by default. Override the base URL and the **same code** drives a local model, a self-hosted cluster, or a third-party gateway:

```python
from openai import OpenAI

# OpenAI proper
client = OpenAI()

# A local server — llama.cpp / vLLM / LM Studio / Ollama / TGI
client = OpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")

# A hosted gateway — Groq / Together / Fireworks / OpenRouter / DeepSeek / xAI / z.ai …
client = OpenAI(base_url="https://api.groq.com/openai/v1", api_key=os.environ["GROQ_API_KEY"])
```

This skill teaches your coding agent (Claude Code, and other skill-aware agents) to **write that code correctly for any endpoint** — and, just as importantly, to know **which features survive** when you leave OpenAI proper.

---

## Why this exists

"OpenAI-compatible" is a wire format that dozens of servers implement — but it's a **spectrum, not a guarantee**. A local `llama.cpp` server speaks Chat Completions and streaming, but may not implement strict JSON-schema outputs, parallel tool calls, the Responses API, or vision. Agents that assume "OpenAI-compatible = full OpenAI" write code that 400s on the endpoint you actually use.

This skill encodes the real-world knowledge:

- **`base_url` is the headline** — presets and gotchas for 15+ endpoints, so pointing at a new backend is copy-paste, not guesswork.
- **Discover, don't assume** — no hardcoded model list; the endpoint defines its models (`GET /v1/models`) and its prices.
- **Portability is a first-class concern** — a compatibility matrix marks every feature as universal / common / endpoint-dependent / OpenAI-only, with graceful-degradation fallbacks.

---

## Supported endpoints

Drop-in `base_url` presets (see [`shared/endpoints.md`](shared/endpoints.md) for the full table + auth notes):

| Kind | Endpoints |
|---|---|
| **First-party** | OpenAI, Azure OpenAI |
| **Local / self-hosted** | vLLM, Ollama, llama.cpp (`llama-server`), LM Studio, Text Generation Inference (TGI), LocalAI, SGLang |
| **Gateways / providers** | Groq, Together, Fireworks, OpenRouter, DeepSeek, xAI (Grok), Perplexity, DeepInfra, Cerebras, Mistral, z.ai / Zhipu GLM, LiteLLM proxy |

> Any server that answers `GET /v1/models` and `POST /v1/chat/completions` in the OpenAI format works — these are just the ones with documented presets.

---

## What it covers

Across **8 languages** (Python, TypeScript/JS, Go, Java/Kotlin, Ruby, C#/.NET, PHP, and cURL):

- ✅ Client init + `base_url` / `baseURL` (incl. the Azure special-case client)
- ✅ Chat Completions, system/developer prompts, multi-turn
- ✅ **Streaming** (SSE, `[DONE]`, delta accumulation, `stream_options.include_usage`)
- ✅ **Function / tool calling** — the loop, parallel calls, `tool_choice`, `strict`
- ✅ **Structured outputs** — JSON mode vs strict JSON-Schema, Pydantic/Zod parse helpers
- ✅ **Vision**, **embeddings**, **reasoning models** (`reasoning_effort`, `max_completion_tokens`, DeepSeek `reasoning_content`, `<think>` tags)
- ✅ **Error handling** — typed exception class per SDK, retry guidance
- ✅ **Feature compatibility** per endpoint + degradation cheatsheet
- ✅ **Migration** guide from the Anthropic Messages API to the OpenAI format

---

## Feature portability (the honest part)

A teaser of [`shared/compatibility.md`](shared/compatibility.md) — the file that keeps your agent from promising a feature the endpoint doesn't have:

| Feature | Portability |
|---|---|
| Chat Completions, roles, `max_tokens`, streaming | **Universal** |
| Function/tool calling | Common — parallel calls & `strict` vary |
| Strict `json_schema` structured outputs | OpenAI + newer vLLM/TGI — **often absent on local servers** |
| Vision, embeddings | Model/endpoint-dependent |
| `reasoning_effort`, reasoning tokens | OpenAI tiers + a few compat servers |
| Responses API, Batch, Files, Assistants | **OpenAI-first-party — assume absent elsewhere** |
| Prompt caching | OpenAI automatic; others vary |

---

## Install

### As a Claude Code / agent skill (recommended)

```bash
# via the skills CLI — installs into your agent(s) automatically
npx skills add https://github.com/groxaxo/openai-compatible-skill
```

Or install manually by cloning and symlinking into your agent's skills directory:

```bash
git clone https://github.com/groxaxo/openai-compatible-skill.git ~/.agents/skills/openai-api
ln -s ~/.agents/skills/openai-api ~/.claude/skills/openai-api      # Claude Code
# (repeat for ~/.windsurf/skills, ~/.hermes/skills, etc.)
```

Once installed, the agent picks it up automatically and can be invoked with `/openai-api`.

### Just want the reference?

Every file is plain Markdown — browse [`SKILL.md`](SKILL.md) and the [`shared/`](shared/) + `{language}/openai-api/` directories directly.

---

## How it works

This is an **agent skill** using progressive disclosure — the agent reads only what a task needs:

1. **[`SKILL.md`](SKILL.md)** — the router. Loaded first; decides endpoint, language, and which files to read. Triggers on OpenAI/`base_url`/local-server/gateway cues; defers to a Claude skill when the target is the Anthropic SDK.
2. **[`shared/`](shared/)** — 12 language-agnostic concept files (`endpoints`, `compatibility`, `tool-use-concepts`, `structured-outputs`, `reasoning-models`, `streaming-concepts`, `responses-api`, `prompt-caching`, `error-codes`, `models`, `migrate-from-anthropic`, `live-sources`).
3. **`{language}/openai-api/`** — `README.md` + `tool-use.md` + `streaming.md` per language, with verified, idiomatic SDK code.
4. **[`curl/`](curl/examples.md)** — raw-HTTP reference for shells and unsupported languages.

### Subcommands
- `/openai-api endpoints` — base-URL + auth presets for a given endpoint/language
- `/openai-api compat` — "will feature X work on endpoint Y?"
- `/openai-api migrate-from-anthropic` — translate Claude Messages-API code to the OpenAI format

---

## Repo layout

```
SKILL.md                     # router / entry point
shared/                      # 12 language-agnostic concept docs
  endpoints.md               #   ← base_url presets for every endpoint
  compatibility.md           #   ← what's portable vs OpenAI-only
  ...
python/openai-api/           # README • tool-use • streaming
typescript/openai-api/
go/  java/  ruby/  csharp/  php/openai-api/
curl/examples.md
LICENSE.txt  NOTICE.md
```

---

## Attribution & license

Licensed under **Apache 2.0** (see [`LICENSE.txt`](LICENSE.txt)).

The **structure and reading-guide conventions** are adapted from Anthropic's open-source [`claude-api`](https://github.com/anthropics/skills) skill; **all API content is OpenAI-format and original to this project.** See [`NOTICE.md`](NOTICE.md) for details. OpenAI and the third-party endpoint names are trademarks of their respective owners; this project is not affiliated with or endorsed by any of them.

## Contributing

Endpoints move fast — base URLs, model ids, and SDK signatures drift. PRs that add an endpoint preset, fix an SDK detail against the official repo, or extend the compatibility matrix are welcome. Please cite the source you verified against (official SDK repo or provider docs).
