# Function / Tool Calling — TypeScript

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the TypeScript code.

## Define tools

```ts
import type { ChatCompletionTool } from "openai/resources/chat/completions";

const tools: ChatCompletionTool[] = [{
  type: "function",
  function: {
    name: "get_weather",
    description: "Get current weather for a city",
    parameters: {
      type: "object",
      properties: { location: { type: "string", description: "City name" } },
      required: ["location"],
      additionalProperties: false,
    },
    // strict: true,   // OpenAI: constrain arguments to the schema exactly (no-op elsewhere)
  },
}];
```

## The tool loop (manual — portable)

```ts
import type { ChatCompletionMessageParam } from "openai/resources/chat/completions";

function getWeather(location: string): string {
  return `72F and sunny in ${location}`;
}

const TOOLS_IMPL: Record<string, (args: any) => string> = {
  get_weather: (args) => getWeather(args.location),
};

const messages: ChatCompletionMessageParam[] = [
  { role: "user", content: "What's the weather in Paris?" },
];

while (true) {
  const resp = await client.chat.completions.create({
    model: MODEL, messages, tools, max_tokens: 1024,
    // parallel_tool_calls: false,   // OpenAI: force one call at a time
  });
  const msg = resp.choices[0].message;

  if (resp.choices[0].finish_reason !== "tool_calls" || !msg.tool_calls) {
    console.log(msg.content);        // normal answer — done
    break;
  }

  // Append the assistant message verbatim (carries tool_calls)
  messages.push(msg);

  // One tool result per tool_call_id — all appended before the next request
  for (const call of msg.tool_calls) {
    if (call.type !== "function") continue;               // newer SDKs can carry other tool-call types
    const args = JSON.parse(call.function.arguments);     // arguments is a JSON STRING
    let result: string;
    try {
      result = TOOLS_IMPL[call.function.name](args);
    } catch (e) {
      result = `error: ${e}`;                             // still return a result; don't drop it
    }
    messages.push({ role: "tool", tool_call_id: call.id, content: result });
  }
}
```

Key points (see `shared/tool-use-concepts.md`):

- `call.function.arguments` is a **JSON string** — always `JSON.parse` it.
- Every `tool_call_id` needs exactly one matching `{ role: "tool", ... }` message or the next call 400s.
- Parallel calls come as multiple entries in `msg.tool_calls` — loop over all of them.

## Forcing / restricting tool choice

```ts
tool_choice: "auto"       // default when tools present
tool_choice: "none"       // don't call a tool this turn
tool_choice: "required"   // must call some tool (OpenAI; not universal)
tool_choice: { type: "function", function: { name: "get_weather" } }   // force one (OpenAI)
```

On endpoints that ignore `"required"`/named forcing, prompt-instruct and check whether `msg.tool_calls` is populated.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `response_format`, define one tool whose `parameters` is your schema, force it, and read the arguments:

```ts
const resp = await client.chat.completions.create({
  model: MODEL, messages, tools: [extractTool],
  tool_choice: { type: "function", function: { name: "extract" } },
});
const call = resp.choices[0].message.tool_calls![0];
if (call.type === "function") {
  const data = JSON.parse(call.function.arguments);
}
```

## SDK typed helpers

Use `openai/resources/chat/completions` types instead of hand-rolling objects where you want type-checking (`ChatCompletionMessageParam`, `ChatCompletionTool`, `ChatCompletionToolMessageParam`, …; also available as `OpenAI.Chat.Completions.*` off the default import). Don't redefine equivalents.

For an automated loop, `client.chat.completions.runTools({ ..., tools })` executes provided JS functions and iterates until done — convenient but OpenAI-helper-specific (behavior depends on the endpoint); the manual loop above is the portable baseline. Streaming tool calls (fragment accumulation by `index`) are covered in `streaming.md`.
