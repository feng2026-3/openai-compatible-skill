# OpenAI API — TypeScript / JavaScript (`openai`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set `baseURL`. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

## Installation

```bash
npm install openai
```

Node 18+ (built-in `fetch`) or any runtime with a WHATWG `fetch`. Zod is only needed for the `parse` helper below (`npm install zod`).

## Client Initialization

```ts
import OpenAI from "openai";

// OpenAI proper — reads OPENAI_API_KEY (and OPENAI_BASE_URL if set) from env
const client = new OpenAI();

// Any OpenAI-compatible endpoint — the one line that makes this portable
const compat = new OpenAI({
  baseURL: "http://localhost:8000/v1",              // vLLM / llama.cpp / LM Studio / Ollama / gateway
  apiKey: process.env.OPENAI_API_KEY ?? "not-needed", // local servers ignore it, but the SDK requires a NON-EMPTY string
});

// Azure is a distinct client — deployment name as model, apiVersion required
import { AzureOpenAI } from "openai";
const az = new AzureOpenAI({
  endpoint: "https://<res>.openai.azure.com",
  apiKey: process.env.AZURE_OPENAI_API_KEY,
  apiVersion: "2024-10-21",
});
```

There is no separate async client in JS — every method returns a `Promise`, so `await` it. The SDK runs in Node, Deno, Bun, edge runtimes, and (with `dangerouslyAllowBrowser: true`) the browser.

> Keep the model id in one place — `const MODEL = process.env.MODEL ?? "gpt-4o"` — so switching endpoints is a config change. Discover with `client.models.list()`; see `shared/models.md`.

## Client Configuration

```ts
const client = new OpenAI({
  baseURL: "http://localhost:8000/v1",
  apiKey: "not-needed",
  timeout: 60_000,        // MILLISECONDS in JS (default 600_000 / 10 min) — contrast with Python's seconds
  maxRetries: 3,          // default 2; retries 408/409/429/5xx + connection errors; 0 disables
  defaultHeaders: { "X-Title": "my-app" },   // some gateways need extra headers (OpenRouter, org/project)
});

// Per-request override without mutating the client — pass RequestOptions as the 2nd arg
const resp = await client.chat.completions.create(
  { model: MODEL, messages },
  { timeout: 5_000, maxRetries: 0 },
);
```

Set `OPENAI_LOG=debug` (or `logLevel: "debug"` on the client) for SDK logging. For a proxy/custom transport, pass a custom `fetch` in the client options.

## Basic Chat Request

```ts
const MODEL = process.env.MODEL ?? "gpt-4o";   // or whatever the endpoint serves — discover via client.models.list()

const resp = await client.chat.completions.create({
  model: MODEL,
  messages: [
    { role: "system", content: "You are a helpful assistant." },
    { role: "user", content: "What is the capital of France?" },
  ],
  max_tokens: 1024,
});

console.log(resp.choices[0].message.content);
console.log(resp.choices[0].finish_reason);   // "stop" | "length" | "tool_calls" | "content_filter"
console.log(resp.usage?.prompt_tokens, resp.usage?.completion_tokens, resp.usage?.total_tokens);
```

The API is **stateless** — resend the full `messages` list each turn (append the assistant reply and the next user message).

## System / Developer Prompts

`{ role: "system", content: "..." }` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `{ role: "developer", ... }` (`system` is still accepted and mapped) — keep `system` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Pass an `image_url` content part — a hosted URL or an inline `data:` URL:

```ts
import { readFileSync } from "node:fs";

const b64 = readFileSync("image.png").toString("base64");

const resp = await client.chat.completions.create({
  model: MODEL,
  messages: [{
    role: "user",
    content: [
      { type: "text", text: "What's in this image?" },
      { type: "image_url", image_url: { url: `data:image/png;base64,${b64}` } },
      // or a hosted URL:
      // { type: "image_url", image_url: { url: "https://example.com/x.png" } },
    ],
  }],
});
```

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must also tell the model to produce JSON.

```ts
const resp = await client.chat.completions.create({
  model: MODEL,
  messages: [{ role: "user", content: 'Return {"title":..,"year":..} as JSON for the movie Alien.' }],
  response_format: { type: "json_object" },
});
const data = JSON.parse(resp.choices[0].message.content!);
```

**Strict schema via Zod (OpenAI + newer servers):** typed, schema-guaranteed.

```ts
import { z } from "zod";
import { zodResponseFormat } from "openai/helpers/zod";

const Movie = z.object({ title: z.string(), year: z.number().int() });

const completion = await client.chat.completions.parse({   // older SDKs: client.beta.chat.completions.parse
  model: MODEL,
  messages: [{ role: "user", content: "Extract the movie: Alien (1979)." }],
  response_format: zodResponseFormat(Movie, "movie"),
});

const movie = completion.choices[0].message.parsed;        // { title, year } | null
const refusal = completion.choices[0].message.refusal;     // safety refusal comes back here (string | null)
if (refusal) console.log("refused:", refusal);
```

`parse()` targets OpenAI strict `json_schema` — use it only on endpoints that support it; otherwise use JSON mode + `JSON.parse` + validation.

## Reasoning Models

```ts
const resp = await client.chat.completions.create({
  model: "o4-mini",                     // a reasoning model the endpoint serves
  messages: [{ role: "user", content: "Prove there are infinitely many primes." }],
  reasoning_effort: "medium",           // "low" | "medium" | "high" (OpenAI); may 400 elsewhere
  max_completion_tokens: 4096,          // NOT max_tokens on OpenAI reasoning models
  // do NOT pass temperature/top_p — reasoning models reject/ignore them
});

console.log(resp.choices[0].message.content);
console.log(resp.usage?.completion_tokens_details?.reasoning_tokens);  // hidden reasoning count (OpenAI)
// DeepSeek reasoner: (resp.choices[0].message as any).reasoning_content — strip before echoing history
```

See `shared/reasoning-models.md`.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```ts
const emb = await client.embeddings.create({
  model: "text-embedding-3-small",
  input: ["hello", "world"],
});
const vectors = emb.data.map((d) => d.embedding);   // number[][]
console.log(emb.usage.prompt_tokens);
```

## Model Discovery

```ts
const models = await client.models.list();
for (const m of models.data) console.log(m.id);
```

Don't hardcode or assume model ids/prices — the set depends on the endpoint. See `shared/models.md`.

## Multi-Turn Conversations

```ts
import type { ChatCompletionMessageParam } from "openai/resources/chat/completions";

const messages: ChatCompletionMessageParam[] = [
  { role: "system", content: "You are concise." },
];

async function send(userText: string): Promise<string> {
  messages.push({ role: "user", content: userText });
  const resp = await client.chat.completions.create({ model: MODEL, messages, max_tokens: 1024 });
  const reply = resp.choices[0].message.content ?? "";
  messages.push({ role: "assistant", content: reply });
  return reply;
}

await send("My name is Alice.");
await send("What's my name?");   // remembers because full history is resent
```

## Error Handling

Use the SDK's typed error classes — check from most specific to least specific, never string-match:

```ts
import OpenAI from "openai";

try {
  const resp = await client.chat.completions.create({ model: MODEL, messages });
} catch (err) {
  if (err instanceof OpenAI.NotFoundError) {
    console.log("Unknown model, or this endpoint doesn't implement the route");
  } else if (err instanceof OpenAI.AuthenticationError) {
    console.log("Bad API key");
  } else if (err instanceof OpenAI.RateLimitError) {
    const retryAfter = err.headers?.["retry-after"] ?? "10";  // v5: err.headers.get("retry-after")
    console.log(`Rate limited; retry after ${retryAfter}s`);
  } else if (err instanceof OpenAI.BadRequestError) {
    console.log(`Bad request (maybe an unsupported feature on this endpoint): ${err.message}`);
  } else if (err instanceof OpenAI.APIConnectionError) {
    console.log("Network error — check baseURL and that the server is up");
  } else if (err instanceof OpenAI.APIError) {
    console.log(err.status && err.status >= 500 ? "Server error, retry later" : `API error: ${err.message}`);
  } else {
    throw err;
  }
}
```

All classes extend `OpenAI.APIError` with a typed `status` field; connection failures surface as `APIConnectionError` / `APIConnectionTimeoutError` (no `status`). Full class table and retry guidance: `shared/error-codes.md`.

---

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
