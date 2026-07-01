# Streaming — TypeScript

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the TypeScript code.

## Basic streaming

```ts
const stream = await client.chat.completions.create({
  model: MODEL,
  messages: [{ role: "user", content: "Write a haiku about the sea." }],
  max_tokens: 1024,
  stream: true,
  stream_options: { include_usage: true },   // get a final usage chunk (OpenAI + many servers)
});

for await (const chunk of stream) {
  const delta = chunk.choices[0]?.delta?.content;
  if (delta) process.stdout.write(delta);              // undefined on role/tool chunks — skip
  if (chunk.usage) process.stdout.write(`\n[tokens: ${chunk.usage.total_tokens}]\n`);  // final chunk: empty choices + usage
}
```

Default to streaming for long outputs / high `max_tokens` to avoid client and proxy read timeouts.

## Accumulate the full message

```ts
let full = "";
for await (const chunk of stream) {
  full += chunk.choices[0]?.delta?.content ?? "";
}
```

Or use the streaming helper, which assembles the final object for you and exposes events. Note `stream()` returns **synchronously** (no `await`) — it is itself async-iterable *and* an event emitter:

```ts
const stream = client.chat.completions.stream({
  model: MODEL,
  messages: [{ role: "user", content: "Hi" }],
});

stream.on("content", (delta) => process.stdout.write(delta));   // delta string per chunk

const final = await stream.finalChatCompletion();               // full ChatCompletion
console.log(final.choices[0].message.content);
```

## Streaming tool calls

Tool-call fragments accumulate by `index`; `function.arguments` is a string built across chunks — concatenate, then `JSON.parse` once complete.

```ts
type Slot = { id?: string; name?: string; args: string };
const acc: Record<number, Slot> = {};

const stream = await client.chat.completions.create({
  model: MODEL, messages, tools, stream: true,
});

for await (const chunk of stream) {
  const choice = chunk.choices[0];
  if (!choice) continue;
  for (const tc of choice.delta.tool_calls ?? []) {
    const slot = (acc[tc.index] ??= { args: "" });
    if (tc.id) slot.id = tc.id;
    if (tc.function?.name) slot.name = tc.function.name;
    if (tc.function?.arguments) slot.args += tc.function.arguments;
  }
  if (choice.finish_reason === "tool_calls") {
    for (const slot of Object.values(acc)) {
      const callArgs = JSON.parse(slot.args);
      // execute slot.name with callArgs, then append a { role: "tool", ... } message
    }
  }
}
```

The `stream()` helper can do this for you: `stream.on("tool_calls.function.arguments.done", (e) => ...)` fires once per call with the assembled `arguments` — but that accumulation event is OpenAI-helper-specific, so the manual loop above is the portable baseline.

## Async

All requests are async in JS already — the `for await` loop above *is* the async pattern; there is no separate async client. For event-driven consumption use the `stream()` helper's `.on("content" | "chunk" | "finalChatCompletion", …)` events shown above.

**Notes:** the Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request. If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code. `stream_options.include_usage` is ignored by some compat servers (you get no final usage chunk).
