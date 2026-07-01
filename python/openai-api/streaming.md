# Streaming — Python

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the Python code.

## Basic streaming

```python
stream = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "Write a haiku about the sea."}],
    max_tokens=1024,
    stream=True,
    stream_options={"include_usage": True},   # get a final usage chunk (OpenAI + many servers)
)

for chunk in stream:
    if chunk.choices:
        delta = chunk.choices[0].delta
        if delta.content:                     # None on role/tool chunks — skip
            print(delta.content, end="", flush=True)
    elif chunk.usage:                          # final chunk has empty choices + usage
        print(f"\n[tokens: {chunk.usage.total_tokens}]")
```

Default to streaming for long outputs / high `max_tokens` to avoid client and proxy read timeouts.

## Accumulate the full message

```python
parts = []
for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        parts.append(chunk.choices[0].delta.content)
full_text = "".join(parts)
```

Or use the streaming helper, which assembles the final object for you:

```python
with client.chat.completions.stream(
    model=MODEL, messages=[{"role": "user", "content": "Hi"}],
) as stream:
    for event in stream:
        if event.type == "content.delta":
            print(event.delta, end="", flush=True)
    final = stream.get_final_completion()      # full ChatCompletion
print(final.choices[0].message.content)
```

## Streaming tool calls

Tool-call fragments accumulate by `index`; `function.arguments` is a string built across chunks — concatenate, then `json.loads` once complete.

```python
import json

acc = {}   # index -> {"id":..., "name":..., "args": ""}

stream = client.chat.completions.create(
    model=MODEL, messages=messages, tools=tools, stream=True,
)
for chunk in stream:
    if not chunk.choices:
        continue
    for tc in (chunk.choices[0].delta.tool_calls or []):
        slot = acc.setdefault(tc.index, {"id": None, "name": None, "args": ""})
        if tc.id:
            slot["id"] = tc.id
        if tc.function and tc.function.name:
            slot["name"] = tc.function.name
        if tc.function and tc.function.arguments:
            slot["args"] += tc.function.arguments
    if chunk.choices[0].finish_reason == "tool_calls":
        for slot in acc.values():
            call_args = json.loads(slot["args"])
            # execute slot["name"] with call_args, then append a {"role":"tool", ...} message
```

## Async streaming

```python
stream = await aclient.chat.completions.create(
    model=MODEL, messages=[{"role": "user", "content": "Hi"}], stream=True,
)
async for chunk in stream:
    if chunk.choices and chunk.choices[0].delta.content:
        print(chunk.choices[0].delta.content, end="", flush=True)
```

**Notes:** the Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request. If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code. `include_usage` is ignored by some compat servers.
