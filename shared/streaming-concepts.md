# Streaming concepts (SSE)

Set `stream: true` and the endpoint returns **Server-Sent Events**: lines of `data: {json}`, one `chat.completion.chunk` per event, terminated by a literal `data: [DONE]`. Prefer the SDK's streaming iterator/accumulator over parsing SSE by hand; use raw SSE only for cURL / no-SDK.

## Chunk shape
```json
{"id":"chatcmpl-…","object":"chat.completion.chunk","choices":[
  {"index":0,"delta":{"content":"Hel"},"finish_reason":null}]}
```
- Text tokens are in `choices[0].delta.content`. The **first** chunk's delta carries `{"role":"assistant"}` (often with empty/absent content); **role/tool** chunks may have `content: null` — skip `None`.
- The **last** content chunk has `finish_reason` set (`stop`, `length`, `tool_calls`, `content_filter`).
- Concatenate `delta.content` across chunks to build the full text.

## Usage while streaming
Streamed responses omit `usage` by default. Request it:
```json
{"stream": true, "stream_options": {"include_usage": true}}
```
The server then emits a **final chunk with an empty `choices` array and a `usage` object** (`prompt_tokens`, `completion_tokens`, `total_tokens`). Supported on OpenAI and many compat servers; **silently ignored by some** — don't rely on it on unknown endpoints.

## Streaming tool calls
Tool calls stream as fragments. Each chunk carries `choices[0].delta.tool_calls`, an array where each element has an **`index`** and partial fields:
```json
{"delta":{"tool_calls":[{"index":0,"id":"call_abc","type":"function",
  "function":{"name":"get_weather","arguments":"{\"loc"}}]}}
```
Accumulate by `index`: the `id` and `name` arrive once (usually in the first fragment for that index); `function.arguments` is a **string built up across chunks** — concatenate, then `json.loads()` once complete. `finish_reason: "tool_calls"` marks the end. Multiple indices = parallel tool calls.

## Practical rules
- Use the SDK accumulator to get the final assembled message (e.g. Python `stream` + `.get_final_completion()` on the `.stream()` helper; TS `stream.finalChatCompletion()`; or just iterate and concatenate). Don't wrap raw events in ad-hoc promises.
- Always default to streaming for long outputs / high token caps to avoid read timeouts on the client and intermediate proxies.
- On a mid-stream disconnect you must restart the request — the Chat Completions stream is not resumable.
- Some proxies buffer SSE (breaking incremental display). If tokens arrive all-at-once through a gateway, the proxy — not your code — is buffering.
