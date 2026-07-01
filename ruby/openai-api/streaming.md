# Streaming — Ruby

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the Ruby code for the official `openai` gem.

> **`create` does not stream.** In this SDK `client.chat.completions.create(stream: true)` raises `ArgumentError`. Use one of two dedicated methods:
> - **`stream_raw`** → yields raw `ChatCompletionChunk`s (`chunk.choices[0].delta.content`). This mirrors the wire format and is the **portable** path across compatible endpoints. Shown first below.
> - **`stream`** → a higher-level helper that yields typed events and assembles the message for you. OpenAI-SDK sugar; convenient, but lean on `stream_raw` for unknown/local endpoints.

## Basic streaming (`stream_raw`, portable)

```ruby
stream = client.chat.completions.stream_raw(
  model: MODEL,
  messages: [{ role: "user", content: "Write a haiku about the sea." }],
  max_tokens: 1024,
  stream_options: { include_usage: true }   # ask for a final usage-only chunk (OpenAI + many servers)
)

stream.each do |chunk|
  if chunk.choices.any?
    delta = chunk.choices[0].delta
    print delta.content if delta.content    # nil on role/tool chunks — skip
  elsif chunk.usage                         # final chunk has empty choices + usage
    puts "\n[tokens: #{chunk.usage.total_tokens}]"
  end
end
```

Default to streaming for long outputs / high `max_tokens` to avoid client and proxy read timeouts. Calling `.each` consumes and auto-closes the stream; `break` also cleans up. If you don't consume it, call `stream.close`.

## Accumulate the full message

```ruby
parts = []
stream.each do |chunk|
  next if chunk.choices.empty?
  c = chunk.choices[0].delta.content
  parts << c if c
end
full_text = parts.join
```

## Higher-level helper (`stream`, typed events)

`stream` yields typed event objects and also exposes a `.text` enumerator of just the text fragments:

```ruby
stream = client.chat.completions.stream(
  model: MODEL,
  messages: [{ role: "user", content: "Write a haiku about the sea." }]
)

# Simplest: only the text
stream.text.each { |text| print text }

# Or pattern-match on events for finer control
stream.each do |event|
  case event
  when OpenAI::Streaming::ChatContentDeltaEvent
    print event.delta
  when OpenAI::Streaming::ChatContentDoneEvent
    # content finished for this choice
  end
end
```

This helper is OpenAI-specific convenience; on non-OpenAI endpoints prefer `stream_raw` above.

## Streaming tool calls

**Raw path (portable):** tool-call fragments accumulate by `index`; `function.arguments` is a string built across chunks — concatenate, then `JSON.parse` once complete.

```ruby
require "json"

acc = {}   # index => { id:, name:, args: "" }

stream = client.chat.completions.stream_raw(
  model: MODEL, messages: messages, tools: tools
)
stream.each do |chunk|
  next if chunk.choices.empty?
  choice = chunk.choices[0]

  (choice.delta.tool_calls || []).each do |tc|
    slot = (acc[tc.index] ||= { id: nil, name: nil, args: "" })
    slot[:id]   = tc.id if tc.id
    if tc.function
      slot[:name]  = tc.function.name if tc.function.name
      slot[:args] << tc.function.arguments if tc.function.arguments
    end
  end

  if choice.finish_reason  # "tool_calls" once the calls are complete
    acc.each_value do |slot|
      call_args = JSON.parse(slot[:args])
      # execute slot[:name] with call_args, then append a { role: "tool", ... } message
    end
  end
end
```

**Helper path:** the `stream` helper emits `OpenAI::Streaming::ChatFunctionToolCallArgumentsDeltaEvent` (`.arguments_delta`, plus `.parsed` when the tool was defined as a typed model) and `ChatFunctionToolCallArgumentsDoneEvent` (`.name`, `.arguments` — the finished JSON string — and `.parsed`), so you don't hand-accumulate fragments:

```ruby
stream.each do |event|
  case event
  when OpenAI::Streaming::ChatFunctionToolCallArgumentsDoneEvent
    args = JSON.parse(event.arguments)   # or event.parsed for a typed model
    # execute event.name with args
  end
end
```

## Notes

- The Ruby SDK is synchronous — there is no separate async streaming client; iterate on your own thread if you need concurrency.
- The Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request.
- If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code.
- `stream_options: { include_usage: true }` is ignored by some compat servers (no final usage chunk) — guard for `chunk.usage` being absent.
