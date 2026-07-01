# Function / tool calling — concepts

Tool calling lets the model ask *you* to run a function and feed the result back. You own the loop; the portable Chat Completions surface has no server-run agent.

## Tool definition
```json
"tools": [{
  "type": "function",
  "function": {
    "name": "get_weather",
    "description": "Get current weather for a city",
    "parameters": {
      "type": "object",
      "properties": {"location": {"type": "string", "description": "City name"}},
      "required": ["location"],
      "additionalProperties": false
    }
  }
}]
```
Note **`parameters`** holds the JSON Schema (Anthropic calls this `input_schema`). Keep names `^[a-zA-Z0-9_-]+$`.

## The loop
1. Call `chat.completions.create(model, messages, tools=...)`.
2. If `choices[0].finish_reason == "tool_calls"`, the assistant message has `tool_calls: [{id, type:"function", function:{name, arguments}}]`.
3. **Append the assistant message verbatim** (including `tool_calls`) to `messages`.
4. For **each** tool call: parse `function.arguments` (a JSON **string** → `json.loads`), execute your function, and append a result message:
   ```json
   {"role": "tool", "tool_call_id": "<the id>", "content": "<result as string>"}
   ```
5. Call again. Repeat until `finish_reason` is `stop` (a normal text answer).

**Every** `tool_call_id` from the assistant message must get exactly one matching `tool` message before the next request, or the API 400s.

## Parallel tool calls
One assistant message may contain several `tool_calls`. Execute them (concurrently if you like) and return **one `tool` message per `tool_call_id`**, all appended before the next call. Disable with `parallel_tool_calls=false`. Many local servers only ever emit one call per turn — code defensively (loop over the array regardless).

## `tool_choice`
- `"auto"` (default when tools present) — model decides.
- `"none"` — never call a tool this turn.
- `"required"` — must call *some* tool (OpenAI; not universal).
- `{"type":"function","function":{"name":"get_weather"}}` — force a specific tool (OpenAI; not universal).

On endpoints that ignore `"required"`/named forcing, prompt-instruct instead and check whether `tool_calls` came back.

## `strict` mode (OpenAI)
Set `"strict": true` inside the `function` object to constrain `arguments` to the schema exactly (same schema rules as strict structured outputs: `additionalProperties:false`, all props required). Elsewhere it's a no-op — **always validate `arguments` yourself** after parsing.

## Errors and edge cases
- **`arguments` is always a JSON string.** Parse it; never regex/substring the raw text. Reasoning/quantized models sometimes emit odd escaping — `json.loads` handles it, ad-hoc parsing won't.
- **Tool failed?** Still return a `tool` message — put an error description in `content` (some code adds `"is_error"`-style hints in the text). Dropping the result 400s the next call.
- **Legacy `functions`/`function_call`** params are deprecated — use `tools`/`tool_calls`. Only fall back to the legacy shape for old servers that require it.
- **Streaming** tool calls arrive as fragments accumulated by `index` — see `streaming-concepts.md`.
