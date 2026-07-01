# The Responses API (`/v1/responses`) — powerful, but usually NOT portable

OpenAI's **Responses API** is a newer, stateful superset of Chat Completions. It is largely **OpenAI-first-party** — most local servers and third-party gateways implement `/v1/chat/completions` but **not** `/v1/responses`. **Default to Chat Completions for anything that must work across endpoints.** Reach for Responses only when the target is confirmed to be OpenAI (or a server that documents Responses support).

## How it differs from Chat Completions
| | Chat Completions | Responses |
|---|---|---|
| Endpoint | `POST /v1/chat/completions` | `POST /v1/responses` |
| Input | `messages: [{role, content}]` | `input:` (string or typed items) + `instructions:` |
| Output | `choices[0].message.content` | `output` (list of typed items); convenience `output_text` |
| State | stateless (you resend history) | can be **stateful** — `store: true` + `previous_response_id` chains turns server-side |
| Built-in tools | none (you run tools) | hosted `web_search`, `file_search`, `code_interpreter`, `computer_use`, MCP |
| Reasoning | `reasoning_effort` param | `reasoning: {effort, summary}`; reasoning state persists across turns |

## Minimal example (OpenAI only)
```python
resp = client.responses.create(
    model="gpt-5",                      # verify id via /v1/models
    instructions="You are concise.",
    input="Explain SSE in one sentence.",
)
print(resp.output_text)

# Chain a follow-up without resending history:
follow = client.responses.create(
    model="gpt-5",
    previous_response_id=resp.id,
    input="Now in French.",
)
```

## When to use which
- **Use Chat Completions** (this skill's default) for: portability across any `base_url`, local/self-hosted models, gateways, and straightforward request/response.
- **Use Responses** for: OpenAI-hosted built-in tools (web/file search, code interpreter, computer use), server-side conversation state, or persistent reasoning across turns — and only when you're committed to OpenAI.

## Do not mix shapes
Responses uses `input`/`instructions`/`output`, not `messages`/`choices`. Don't paste Chat Completions field names into a Responses call (or vice versa), and don't point Responses code at a custom `base_url` unless that endpoint documents Responses support (most return 404). If unsure whether an endpoint supports it, `GET` the model list and consult the provider's docs (`live-sources.md`) — or just use Chat Completions.
