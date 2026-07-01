# Function / Tool Calling — Ruby

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the Ruby code for the official `openai` gem.

## Define tools

The **portable** form is a plain hash matching the wire format — works on OpenAI and any compatible endpoint:

```ruby
tools = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get current weather for a city",
    parameters: {
      type: "object",
      properties: { location: { type: "string", description: "City name" } },
      required: ["location"],
      additionalProperties: false
    }
    # strict: true   # OpenAI: constrain arguments to the schema exactly (no-op / may error elsewhere)
  }
}]
```

The gem also accepts a **typed `OpenAI::BaseModel` subclass** directly in `tools:` (it derives the schema and can parse the arguments into an instance via `tool_call.function.parsed`). That's OpenAI-specific sugar — the plain hash above is what ports across endpoints, so it's used below.

## The tool loop (manual — portable)

```ruby
require "json"

def get_weather(location:)
  "72F and sunny in #{location}"
end

TOOLS_IMPL = { "get_weather" => ->(args) { get_weather(**args.transform_keys(&:to_sym)) } }

messages = [{ role: "user", content: "What's the weather in Paris?" }]

loop do
  resp = client.chat.completions.create(
    model: MODEL, messages: messages, tools: tools, max_tokens: 1024
    # parallel_tool_calls: false,  # OpenAI: force one call at a time
  )
  msg = resp.choices[0].message

  calls = msg.tool_calls
  if calls.nil? || calls.empty?
    puts msg.content            # normal answer — done
    break
  end

  # Append the assistant message verbatim (it carries the tool_calls)
  messages << msg.to_h

  # One tool result per tool_call_id — all appended before the next request
  calls.each do |call|
    args = JSON.parse(call.function.arguments)    # arguments is a JSON STRING — parse it
    result =
      begin
        TOOLS_IMPL.fetch(call.function.name).call(args)
      rescue => e
        "error: #{e.message}"                      # still return a result; don't drop it
      end
    messages << { role: "tool", tool_call_id: call.id, content: result.to_s }
  end
end
```

Key points (see `shared/tool-use-concepts.md`):
- `call.function.arguments` is a **JSON string** — always `JSON.parse` it. (`call.function.parsed` is an OpenAI-only convenience when you defined the tool as a `BaseModel`.)
- Every `tool_call_id` needs exactly one matching `{ role: "tool", ... }` message or the next call 400s.
- Parallel calls arrive as multiple entries in `msg.tool_calls` — loop over all of them.
- Check `msg.tool_calls` presence rather than `finish_reason` equality (the latter may be a Symbol or String in this SDK).

## Forcing / restricting tool choice

```ruby
tool_choice: "auto"       # default when tools present
tool_choice: "none"       # don't call a tool this turn
tool_choice: "required"   # must call some tool (OpenAI; not universal)
tool_choice: { type: "function", function: { name: "get_weather" } }  # force one (OpenAI)
```

On endpoints that ignore `"required"`/named forcing, prompt-instruct instead and check whether `msg.tool_calls` came back populated.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `response_format`, define one tool whose `parameters` is your schema, force it, and read the arguments:

```ruby
resp = client.chat.completions.create(
  model: MODEL, messages: messages, tools: [extract_tool],
  tool_choice: { type: "function", function: { name: "extract" } }
)
data = JSON.parse(resp.choices[0].message.tool_calls[0].function.arguments)
```

## Notes

- Streaming tool calls (accumulating `arguments` fragments by `index`) are covered in `streaming.md`.
- When you want typed tool arguments and are targeting OpenAI, defining tools as `OpenAI::BaseModel` subclasses lets the SDK generate the strict schema and hand you `tool_call.function.parsed` — but don't rely on it against non-OpenAI endpoints.
