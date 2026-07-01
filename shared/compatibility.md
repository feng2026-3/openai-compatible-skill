# Compatibility — what's portable across OpenAI-compatible endpoints

"OpenAI-compatible" describes a *wire format*, not a guaranteed feature set. Every server implements the core of `POST /v1/chat/completions`; beyond that, support is uneven. **This file is the source of truth in this skill for portability.** When you're about to use a feature on a non-OpenAI `base_url`, check here first, then feature-detect or degrade gracefully — and tell the user what the endpoint may not support.

## Portability tiers

### ✅ Universal (assume it works everywhere)
- `POST /v1/chat/completions` with `model`, `messages` (`system`/`user`/`assistant` roles), `max_tokens`, `temperature`, `top_p`, `stop`, `seed`, `n`.
- **Streaming** via `stream: true` (SSE, `choices[].delta.content`, terminated by `data: [DONE]`).
- `GET /v1/models` (list; some servers return only `id`/`owned_by`).
- `finish_reason` values `stop` / `length`.
- Multi-turn by resending the full message history (the API is stateless).

### 🟡 Common but verify (most good servers, not all)
- **Function/tool calling** — `tools`, `tool_choice: "auto"|"none"`, `message.tool_calls`, `tool` role results. Small/older servers may not support it at all, or may only emit one call at a time.
- **`stream_options: {include_usage: true}`** — token counts on a final streamed chunk. Widely supported; silently ignored by some.
- **JSON mode** — `response_format: {type: "json_object"}`. Common; requires a "respond in JSON" hint in the prompt.
- **Vision** — `image_url` content parts. Only on vision-capable models *and* servers that parse multimodal content.
- **Embeddings** — `POST /v1/embeddings`. A *separate* model; many chat-only servers omit the endpoint.
- **`reasoning_effort`** and reasoning output — OpenAI reasoning tiers + DeepSeek + some vLLM/TGI deployments. Field for reasoning text varies (`reasoning_content`, inline `<think>`, or hidden).

### 🟠 Endpoint-dependent (do not assume; feature-detect)
- **Strict structured outputs** — `response_format: {type: "json_schema", strict: true}`. OpenAI + newer vLLM (guided decoding) + TGI + a few others. **Absent on many local servers** — fall back to `json_object` + prompt + client-side validation.
- **`tool_choice: "required"`** and **named tool forcing** — OpenAI feature; not universally honored.
- **`parallel_tool_calls`** — OpenAI concept; some servers ignore it or never emit parallel calls.
- **`strict: true`** on a function definition — OpenAI; elsewhere a no-op (still validate arguments yourself).
- **`logprobs` / `top_logprobs`**, **`logit_bias`** — vary widely.
- **`n > 1`** (multiple choices) — many servers only return one.
- **`seed`** reproducibility — accepted broadly but determinism is best-effort.

### 🔴 OpenAI-first-party (assume ABSENT unless the endpoint documents it)
- **Responses API** (`/v1/responses`) — different shape (`input`/`output`/`instructions`); see `responses-api.md`.
- **Batch API** (`/v1/batches`) and **Files API** (`/v1/files`).
- **Assistants / Agents**, built-in tools (web search, code interpreter, file search, computer use).
- **Automatic prompt caching billing** — OpenAI does it transparently; others differ (see `prompt-caching.md`).
- **Fine-tuning**, **moderation** (`/v1/moderations`), **audio** (`/v1/audio/*`) and **images** (`/v1/images/*`) — present on OpenAI and *some* servers; check per endpoint.

## Parameter name gotchas
- **`max_tokens` vs `max_completion_tokens`.** OpenAI reasoning models require `max_completion_tokens` (and count hidden reasoning against it); `max_tokens` is deprecated there. Most *compatible* servers still accept `max_tokens`. Use `max_completion_tokens` for OpenAI reasoning tiers, `max_tokens` for portable/local code.
- **`system` vs `developer` role.** Newer OpenAI reasoning models prefer `developer`; `system` is accepted and mapped. Non-OpenAI servers may not recognize `developer` — keep `system` for portability.
- **`function`s (legacy) vs `tools`.** The old `functions`/`function_call` params are deprecated; use `tools`/`tool_calls`. Some old servers only speak the legacy shape.

## How to feature-detect at runtime
1. **List models:** `GET /v1/models` confirms the endpoint speaks the format and shows available ids.
2. **Try-and-degrade:** attempt the strong feature (e.g. `json_schema`), catch a `400`/`APIStatusError`, and retry with the portable fallback (`json_object` + prompt). Log which path was taken.
3. **Trust the user's endpoint knowledge:** if they say "this is vLLM 0.6 with tool calling," use it. If the endpoint is unknown, prefer the universal subset and mention what you skipped.

## Degradation cheatsheet
| Want | Portable fallback if unsupported |
|---|---|
| `json_schema` strict output | `json_object` mode + schema in the prompt + validate client-side |
| Parallel tool calls | Handle one `tool_call` per turn; loop |
| `tool_choice: "required"` | Prompt-instruct the model to call the tool; check `tool_calls` presence |
| Streamed `usage` | Estimate with a tokenizer, or make a non-streamed follow-up count |
| Vision | Pre-transcribe/caption the image with a separate step |
| Embeddings on a chat-only server | Use a dedicated embeddings endpoint/model (can be a *different* `base_url`) |

**When in doubt, say so.** It's correct to tell the user "I used `json_object` mode because your endpoint may not implement strict `json_schema` — if it's OpenAI or recent vLLM, I can switch to schema-guaranteed output."
