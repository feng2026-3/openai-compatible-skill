# OpenAI API — Ruby (`openai`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set `base_url`. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

> **Use the OFFICIAL gem.** This file documents `openai` (github.com/openai/openai-ruby, `require "openai"`, `OpenAI::Client.new(api_key:, base_url:)`). There is a separate, popular **community** gem named **`ruby-openai`** (github.com/alexrudall/ruby-openai) whose client is `OpenAI::Client.new(access_token:)` with a *different* API surface (`client.chat(parameters: {...})`, responses as plain hashes). They share the `OpenAI::Client` name, so it's easy to mix them up — pick one. Everything below is the official gem only.

## Installation

```bash
gem install openai
```

Or in a Gemfile (check rubygems.org for the current version):

```ruby
gem "openai", "~> 0.68"
```

## Client Initialization

```ruby
require "openai"

# OpenAI proper — reads OPENAI_API_KEY from the environment when api_key is omitted
client = OpenAI::Client.new

# Any OpenAI-compatible endpoint — the one line that makes this portable
client = OpenAI::Client.new(
  base_url: "http://localhost:8000/v1",             # vLLM / llama.cpp / LM Studio / Ollama / gateway
  api_key: ENV.fetch("OPENAI_API_KEY", "not-needed") # local servers ignore it, but it must be NON-EMPTY
)
```

Notes:
- **A non-empty `api_key` is required even for local servers that ignore it** — passing `nil`/`""` raises before any request. Use a placeholder like `"not-needed"`.
- There is no separate async client; the Ruby SDK is synchronous. Run calls on your own threads/fibers if you need concurrency.
- **Azure** has a dedicated constructor (`OpenAI::AzureOpenAI.new(...)` in current versions) where the deployment name is the model and an API version is required — see the gem's `examples/azure_openai.rb`.

> Keep the model id in one place — `MODEL = ENV.fetch("MODEL", "gpt-4o")` — so switching endpoints is a config change. Discover what an endpoint actually serves with `client.models.list` (see Model Discovery). Don't hard-code a specific OpenAI model/price as fact — they change; treat the id as configuration.

## Client Configuration

```ruby
client = OpenAI::Client.new(
  base_url: "http://localhost:8000/v1",
  api_key: "not-needed",
  timeout: 60,      # SECONDS (default 600 / 10 min); pass nil to disable
  max_retries: 3    # default 2; retries connection errors + 408/409/429/5xx; 0 disables
)

# Per-request override without mutating the client (also how you add extra headers)
client.chat.completions.create(
  model: MODEL,
  messages: [{ role: "user", content: "Hi" }],
  request_options: {
    timeout: 5,
    max_retries: 0,
    extra_headers: { "X-Title" => "my-app" }   # some gateways (OpenRouter, org/project) need extra headers
  }
)
```

## Basic Chat Request

```ruby
MODEL = "gpt-4o"   # or whatever the endpoint serves — discover via client.models.list

resp = client.chat.completions.create(
  model: MODEL,
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user",   content: "What is the capital of France?" }
  ],
  max_tokens: 1024
)

choice = resp.choices[0]
puts choice.message.content
puts choice.finish_reason           # "stop" | "length" | "tool_calls" | "content_filter"
puts resp.usage.prompt_tokens
puts resp.usage.completion_tokens
puts resp.usage.total_tokens
```

Response objects expose **method access** (`resp.choices[0].message.content`) and also **hash access** (`resp[:choices][0][:message][:content]`, or `resp.to_h`) — both work. The API is **stateless**: resend the full `messages` array each turn (append the assistant reply and the next user message).

> Enum-like fields (e.g. `finish_reason`) may come back as a **Symbol** rather than a String in this SDK depending on version. If an equality check like `finish_reason == "tool_calls"` behaves oddly, compare against `:tool_calls` or use `.to_s`. In tool loops, prefer checking whether `message.tool_calls` is present (see `tool-use.md`) over matching `finish_reason`.

## System / Developer Prompts

`{ role: "system", content: "..." }` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `{ role: "developer", ... }` (`system` is still accepted and mapped) — keep `system` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Pass an `image_url` part — a hosted URL or an inline `data:` URL:

```ruby
require "base64"

b64 = Base64.strict_encode64(File.binread("image.png"))

resp = client.chat.completions.create(
  model: MODEL,
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "What's in this image?" },
      { type: "image_url", image_url: { url: "data:image/png;base64,#{b64}" } }
      # or a hosted URL:
      # { type: "image_url", image_url: { url: "https://example.com/x.png" } }
    ]
  }]
)
```

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must *also* instruct the model to produce JSON.

```ruby
require "json"

resp = client.chat.completions.create(
  model: MODEL,
  messages: [{ role: "user", content: 'Return {"title":..,"year":..} as JSON for the movie Alien.' }],
  response_format: { type: "json_object" }
)
data = JSON.parse(resp.choices[0].message.content)
```

**Strict JSON Schema (OpenAI + newer servers):** typed, schema-guaranteed. The official gem lets you pass a **typed model class** as `response_format`, and it both generates the strict `json_schema` and parses the reply back into an instance:

```ruby
class Movie < OpenAI::BaseModel
  required :title, String
  required :year,  Integer
end

completion = client.chat.completions.create(
  model: MODEL,
  messages: [{ role: "user", content: "Extract the movie: Alien (1979)." }],
  response_format: Movie
)

choice = completion.choices[0]
if choice.message.refusal        # safety refusal comes back here instead of parsed/content
  puts "refused: #{choice.message.refusal}"
else
  movie = choice.message.parsed  # a Movie instance
  puts "#{movie.title} (#{movie.year})"
end
```

Typed `response_format` targets OpenAI strict `json_schema` — use it only on endpoints that support it. You can also pass a **raw** `response_format: { type: "json_schema", json_schema: { name:, strict: true, schema: {...} } }` hash if you'd rather hand-write the schema. On endpoints without strict-schema support, degrade to JSON mode + `JSON.parse` + your own validation.

## Reasoning Models

```ruby
resp = client.chat.completions.create(
  model: "o4-mini",                  # a reasoning model the endpoint serves
  messages: [{ role: "user", content: "Prove there are infinitely many primes." }],
  reasoning_effort: "medium",        # "low" | "medium" | "high" (OpenAI); may 400 elsewhere
  max_completion_tokens: 4096        # NOT max_tokens on OpenAI reasoning models
  # do NOT pass temperature/top_p — reasoning models reject/ignore them
)
puts resp.choices[0].message.content
```

See `shared/reasoning-models.md`. Hidden reasoning-token counts (when the endpoint reports them) are under `resp.usage.completion_tokens_details`. DeepSeek's reasoner exposes `resp.choices[0].message.reasoning_content` — strip it before echoing history.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```ruby
emb = client.embeddings.create(
  model: "text-embedding-3-small",
  input: ["hello", "world"]
)
vectors = emb.data.map(&:embedding)   # Array<Array<Float>>
puts emb.usage.prompt_tokens
```

## Model Discovery

```ruby
client.models.list.each { |m| puts m.id }   # auto-pages
```

The list reflects what *this* endpoint serves — always the source of truth for the model id. See `shared/models.md`.

## Multi-Turn Conversations

```ruby
messages = [{ role: "system", content: "You are concise." }]

send_turn = lambda do |user_text|
  messages << { role: "user", content: user_text }
  resp = client.chat.completions.create(model: MODEL, messages: messages, max_tokens: 1024)
  reply = resp.choices[0].message.content
  messages << { role: "assistant", content: reply }
  reply
end

send_turn.call("My name is Alice.")
send_turn.call("What's my name?")   # remembers because full history is resent
```

## Error Handling

```ruby
begin
  resp = client.chat.completions.create(model: MODEL, messages: [{ role: "user", content: "Hi" }])
rescue OpenAI::Errors::NotFoundError
  warn "Unknown model, or this endpoint doesn't implement the route"
rescue OpenAI::Errors::AuthenticationError    # 401
  warn "Bad API key"
rescue OpenAI::Errors::RateLimitError => e    # 429
  warn "Rate limited: #{e.message}"
rescue OpenAI::Errors::BadRequestError => e   # 400 — often an unsupported feature on this endpoint
  warn "Bad request: #{e.message}"
rescue OpenAI::Errors::APIStatusError => e    # any non-2xx not caught above
  warn(e.status >= 500 ? "Server error, retry later" : "API error #{e.status}: #{e.message}")
rescue OpenAI::Errors::APIConnectionError     # network / wrong base_url / server down
  warn "Connection error — check base_url and that the server is up"
end
```

Class hierarchy (all under `OpenAI::Errors`): `APIConnectionError` and `APITimeoutError` (no HTTP response); `APIStatusError` (has `.status`) with subclasses `BadRequestError` (400), `AuthenticationError` (401), `PermissionDeniedError` (403), `NotFoundError` (404), `ConflictError` (409), `UnprocessableEntityError` (422), `RateLimitError` (429), `InternalServerError` (≥500). Full table and retry guidance: `shared/error-codes.md`.

---

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
