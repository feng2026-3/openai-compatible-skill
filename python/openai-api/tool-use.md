# Function / Tool Calling — Python

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the Python code.

## Define tools

```python
tools = [{
    "type": "function",
    "function": {
        "name": "get_weather",
        "description": "Get current weather for a city",
        "parameters": {
            "type": "object",
            "properties": {"location": {"type": "string", "description": "City name"}},
            "required": ["location"],
            "additionalProperties": False,
        },
        # "strict": True,   # OpenAI: constrain arguments to the schema exactly (no-op elsewhere)
    },
}]
```

## The tool loop (manual — portable)

```python
import json

def get_weather(location: str) -> str:
    return f"72F and sunny in {location}"

TOOLS_IMPL = {"get_weather": lambda args: get_weather(**args)}

messages = [{"role": "user", "content": "What's the weather in Paris?"}]

while True:
    resp = client.chat.completions.create(
        model=MODEL, messages=messages, tools=tools, max_tokens=1024,
        # parallel_tool_calls=False,  # OpenAI: force one call at a time
    )
    msg = resp.choices[0].message

    if resp.choices[0].finish_reason != "tool_calls":
        print(msg.content)              # normal answer — done
        break

    # Append the assistant message verbatim (carries tool_calls)
    messages.append(msg.model_dump(exclude_none=True))

    # One tool result per tool_call_id — all appended before the next request
    for call in msg.tool_calls:
        args = json.loads(call.function.arguments)     # arguments is a JSON STRING
        try:
            result = TOOLS_IMPL[call.function.name](args)
        except Exception as e:
            result = f"error: {e}"                     # still return a result; don't drop it
        messages.append({
            "role": "tool",
            "tool_call_id": call.id,
            "content": str(result),
        })
```

Key points (see `shared/tool-use-concepts.md`):
- `call.function.arguments` is a **JSON string** — always `json.loads` it.
- Every `tool_call_id` needs exactly one matching `{"role":"tool", ...}` message or the next call 400s.
- Parallel calls come as multiple entries in `msg.tool_calls` — loop over all of them.

## Forcing / restricting tool choice

```python
tool_choice="auto"      # default when tools present
tool_choice="none"      # don't call a tool this turn
tool_choice="required"  # must call some tool (OpenAI; not universal)
tool_choice={"type": "function", "function": {"name": "get_weather"}}  # force one (OpenAI)
```
On endpoints that ignore `"required"`/named forcing, prompt-instruct and check whether `msg.tool_calls` is populated.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `response_format`, define one tool whose `parameters` is your schema, force it, and read the arguments:

```python
resp = client.chat.completions.create(
    model=MODEL, messages=messages, tools=[extract_tool],
    tool_choice={"type": "function", "function": {"name": "extract"}},
)
data = json.loads(resp.choices[0].message.tool_calls[0].function.arguments)
```

## SDK typed helpers

Use `openai.types.chat` types instead of hand-rolling dicts where you want type-checking (`ChatCompletionMessageParam`, `ChatCompletionToolParam`, …). Don't redefine equivalents. Streaming tool calls (fragment accumulation by `index`) are covered in `streaming.md`.
