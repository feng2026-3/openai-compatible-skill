# NOTICE

This `openai-api` skill is an **adaptation** of the structure and reading-guide conventions of Anthropic's `claude-api` skill (installed from https://github.com/anthropics/skills), re-targeted at the **OpenAI API and any OpenAI-compatible endpoint** (configurable `base_url`).

- The layout (per-language `{lang}/openai-api/` directories, `shared/` concept files, a routing `SKILL.md`, a `curl/` reference) mirrors the original so the two skills feel consistent.
- **All API content is OpenAI-format** (Chat Completions, `tools`/`tool_calls`, `response_format`, `finish_reason`, `/v1/models`, `/v1/embeddings`, etc.). No Anthropic Messages-API surface is documented here except in `shared/migrate-from-anthropic.md`, which explains translating between the two.
- `LICENSE.txt` is carried over from the original skill; the original license terms govern the reused structure. OpenAI, product names, and third-party endpoint names are trademarks of their respective owners; this skill is not affiliated with or endorsed by OpenAI or any listed provider.

The design intent: point the official OpenAI SDK at *any* endpoint — OpenAI, Azure, local inference servers (vLLM, Ollama, llama.cpp, LM Studio, TGI), or gateways (Groq, Together, Fireworks, OpenRouter, DeepSeek, z.ai) — by changing the base URL, and know which features survive that change (`shared/compatibility.md`).
