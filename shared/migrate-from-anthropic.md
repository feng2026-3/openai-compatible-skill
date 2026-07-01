# Migrating from the Anthropic Messages API to the OpenAI format

Use this when translating Claude (`anthropic` SDK / `/v1/messages`) code to the OpenAI Chat Completions format — e.g. to run the same app against an OpenAI-compatible endpoint. **Confirm scope first** (which files/directories) before editing.

## Field-by-field mapping
| Anthropic (Messages API) | OpenAI (Chat Completions) |
|---|---|
| `client.messages.create(...)` | `client.chat.completions.create(...)` |
| top-level `system="..."` | a `{"role": "system", "content": "..."}` entry **inside** `messages` (first) |
| `messages=[{role, content}]` (content = string or blocks) | `messages=[{role, content}]` (content = string or **parts**) |
| `max_tokens` (**required**) | `max_tokens` (optional; `max_completion_tokens` for OpenAI reasoning models) |
| `response.content` = list of blocks | `response.choices[0].message.content` = string |
| `response.stop_reason` (`end_turn`/`max_tokens`/`tool_use`/…) | `response.choices[0].finish_reason` (`stop`/`length`/`tool_calls`/…) |
| `response.usage.input_tokens` / `output_tokens` | `response.usage.prompt_tokens` / `completion_tokens` |
| `thinking: {type:"adaptive"}` + `effort` | `reasoning_effort: "..."` (reasoning models only) |
| `cache_control: {type:"ephemeral"}` | *remove it* — OpenAI caches automatically (`prompt-caching.md`) |

## Content blocks → parts
Anthropic text/image blocks become OpenAI content **parts**:
```jsonc
// Anthropic
{"role":"user","content":[
  {"type":"image","source":{"type":"base64","media_type":"image/png","data":"<b64>"}},
  {"type":"text","text":"What is this?"}]}
// OpenAI
{"role":"user","content":[
  {"type":"image_url","image_url":{"url":"data:image/png;base64,<b64>"}},
  {"type":"text","text":"What is this?"}]}
```
Note OpenAI folds base64 images into a `data:` URL string.

## Tools
| Anthropic | OpenAI |
|---|---|
| tool def: `{name, description, input_schema}` | `{"type":"function","function":{name, description, parameters}}` (`input_schema`→`parameters`) |
| assistant `tool_use` block `{id, name, input}` | assistant `tool_calls[]` `{id, type:"function", function:{name, arguments}}` — `input` (object) becomes `arguments` (**JSON string**) |
| user `tool_result` block `{tool_use_id, content}` | `{"role":"tool","tool_call_id":..., "content":...}` |
| `tool_choice: {type:"auto"|"any"|"tool"}` | `tool_choice: "auto"|"required"|{"type":"function",...}` (`any`→`required`) |

The loop is the same shape; only the field names and where results go (a dedicated `tool` role message) change.

## Streaming
Anthropic streams typed events (`content_block_delta`, etc.); OpenAI streams `chat.completion.chunk` objects with `choices[0].delta.content`, ending in `data: [DONE]`. Tool-call arguments stream as concatenated string fragments accumulated by `index` (`streaming-concepts.md`).

## SDK swap
- Python: `from anthropic import Anthropic` → `from openai import OpenAI`; `Anthropic()` → `OpenAI(base_url=..., api_key=...)`.
- TS: `@anthropic-ai/sdk` → `openai`; `new Anthropic()` → `new OpenAI({ baseURL })`.
- Response access: `msg.content[0].text` → `resp.choices[0].message.content`.

## Things with no clean equivalent
- **Anthropic prompt caching breakpoints** → delete; rely on automatic caching + stable prefix.
- **Extended thinking blocks you echo back** → OpenAI hides reasoning; just don't carry it. For DeepSeek, strip `reasoning_content` from history.
- **Server tools / managed agents / Files API** → OpenAI equivalents are the Responses API + hosted tools, and are **not portable** to arbitrary endpoints (`responses-api.md`, `compatibility.md`).

After migrating, run against the target `base_url` and confirm `finish_reason`, tool loop, and streaming all behave — feature support depends on the endpoint (`compatibility.md`).
