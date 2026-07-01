# OpenAI API — cURL / Raw HTTP

The OpenAI wire format is just JSON over HTTP — these examples work against **any** OpenAI-compatible endpoint by changing `BASE_URL`. Use for shell scripts, unsupported languages, or debugging an endpoint. Parse responses with `jq`, never `grep`/`sed` (JSON strings break regex).

## Setup

```bash
export BASE_URL="https://api.openai.com/v1"   # or http://localhost:8000/v1, https://api.groq.com/openai/v1, ...
export API_KEY="$OPENAI_API_KEY"              # any non-empty placeholder for keyless local servers
export MODEL="gpt-4o"                          # discover with the /models call below
```

## Discover models (confirm the endpoint speaks the format)

```bash
curl -s $BASE_URL/models -H "Authorization: Bearer $API_KEY" | jq '.data[].id'
```

## Basic chat

```bash
curl -s $BASE_URL/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "'"$MODEL"'",
    "messages": [
      {"role": "system", "content": "You are helpful."},
      {"role": "user", "content": "What is the capital of France?"}
    ],
    "max_tokens": 1024
  }' | jq -r '.choices[0].message.content'
```

Read other fields:
```bash
resp=$(curl -s $BASE_URL/chat/completions -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"Hi"}]}')
echo "$resp" | jq -r '.choices[0].finish_reason'      # stop | length | tool_calls | content_filter
echo "$resp" | jq -r '.usage | "\(.prompt_tokens)+\(.completion_tokens)=\(.total_tokens)"'
```

## Streaming (SSE)

```bash
curl -N -s $BASE_URL/chat/completions \
  -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
    "model": "'"$MODEL"'",
    "messages": [{"role": "user", "content": "Write a haiku"}],
    "stream": true,
    "stream_options": {"include_usage": true}
  }'
```
Output is `data: {chunk}` lines ending with `data: [DONE]`. Extract the text deltas:
```bash
curl -N -s $BASE_URL/chat/completions -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":"Hi"}],"stream":true}' \
| sed -u 's/^data: //' | grep -v '^\[DONE\]$' \
| jq -rj 'select(.choices[0].delta.content != null) | .choices[0].delta.content'
```

## Tool / function calling

```bash
curl -s $BASE_URL/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model": "'"$MODEL"'",
    "messages": [{"role": "user", "content": "Weather in Paris?"}],
    "tools": [{
      "type": "function",
      "function": {
        "name": "get_weather",
        "description": "Get weather for a city",
        "parameters": {
          "type": "object",
          "properties": {"location": {"type": "string"}},
          "required": ["location"],
          "additionalProperties": false
        }
      }
    }]
  }' | jq '.choices[0].message.tool_calls'
```

Return the result — append the assistant message and a `tool` message (`arguments` is a JSON string, so parse it in your script):
```bash
curl -s $BASE_URL/chat/completions \
  -H "Authorization: Bearer $API_KEY" -H "Content-Type: application/json" \
  -d '{
    "model": "'"$MODEL"'",
    "messages": [
      {"role": "user", "content": "Weather in Paris?"},
      {"role": "assistant", "content": null, "tool_calls": [
        {"id": "call_1", "type": "function",
         "function": {"name": "get_weather", "arguments": "{\"location\":\"Paris\"}"}}
      ]},
      {"role": "tool", "tool_call_id": "call_1", "content": "72F and sunny"}
    ]
  }' | jq -r '.choices[0].message.content'
```

## Structured outputs

JSON mode (portable — also instruct JSON in the prompt):
```bash
-d '{"model":"'"$MODEL"'","response_format":{"type":"json_object"},
     "messages":[{"role":"user","content":"Return {\"title\":,\"year\":} as JSON for Alien."}]}'
```
Strict JSON Schema (OpenAI + newer servers):
```bash
-d '{"model":"'"$MODEL"'",
     "response_format":{"type":"json_schema","json_schema":{"name":"movie","strict":true,
       "schema":{"type":"object","properties":{"title":{"type":"string"},"year":{"type":"integer"}},
                 "required":["title","year"],"additionalProperties":false}}},
     "messages":[{"role":"user","content":"Extract: Alien (1979)."}]}'
```

## Vision

```bash
B64=$(base64 -i image.png | tr -d '\n')
curl -s $BASE_URL/chat/completions -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"'"$MODEL"'","messages":[{"role":"user","content":[
        {"type":"text","text":"What is this?"},
        {"type":"image_url","image_url":{"url":"data:image/png;base64,'"$B64"'"}}]}]}' \
  | jq -r '.choices[0].message.content'
```

## Embeddings

```bash
curl -s $BASE_URL/embeddings -H "Authorization: Bearer $API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"text-embedding-3-small","input":["hello","world"]}' \
  | jq '.data[].embedding | length'
```

## Reasoning models

```bash
-d '{"model":"o4-mini","reasoning_effort":"medium","max_completion_tokens":4096,
     "messages":[{"role":"user","content":"Prove sqrt(2) is irrational."}]}'
# note: max_completion_tokens (not max_tokens); no temperature/top_p on OpenAI reasoning models
```

## Headers reference

| Header | Value | Notes |
|---|---|---|
| `Authorization` | `Bearer <API_KEY>` | Standard auth for every OpenAI-format endpoint |
| `Content-Type` | `application/json` | Required for POST |
| `OpenAI-Organization` / `OpenAI-Project` | ids | OpenAI-only; ignored elsewhere |
| gateway-specific | e.g. OpenRouter `HTTP-Referer`, `X-Title`; Azure `api-key` + `?api-version=` | See `shared/endpoints.md` |

Feature support (json_schema, parallel tools, streamed usage, vision, embeddings, Responses/Batch APIs) **varies by endpoint** — see `shared/compatibility.md`.
