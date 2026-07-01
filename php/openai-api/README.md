# OpenAI API — PHP (`openai-php/client`)

There is **no official OpenAI PHP SDK**. `openai-php/client` is the de-facto community package and is what this file documents. It's pre-1.0 (v0.x), so a minor bump can shift details — verify against the [repo README](https://github.com/openai-php/client) if something here doesn't match.

Works against OpenAI and **any OpenAI-compatible endpoint** — point it with `withBaseUri(...)`. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

## Installation

```bash
composer require openai-php/client
```

This pulls in Guzzle (a PSR-18 client) and PSR-17 factories via auto-discovery, so `OpenAI::client()` / `OpenAI::factory()` work with no extra wiring.

## Client Initialization

The portable entry point is the **factory** with `withBaseUri(...)` — one call re-points the same code at any compatible server.

```php
<?php
require 'vendor/autoload.php';

use OpenAI;

// Any OpenAI-compatible endpoint — the one line that makes this portable
$client = OpenAI::factory()
    ->withApiKey(getenv('OPENAI_API_KEY') ?: 'not-needed') // local servers ignore it, but it must be NON-EMPTY
    ->withBaseUri('http://localhost:8000/v1')              // vLLM / llama.cpp / LM Studio / Ollama / gateway
    ->make();

// OpenAI proper — the simple helper (base URI defaults to https://api.openai.com/v1)
$client = OpenAI::client(getenv('OPENAI_API_KEY'));
```

### `withBaseUri` format — read this, it's a real trap

`withBaseUri()` takes **host + path, and the scheme is optional** (source: `BaseUri::toString()`):

- **No scheme → `https://` is prepended.** Correct for cloud endpoints:
  ```php
  ->withBaseUri('api.openai.com/v1')          // => https://api.openai.com/v1/
  ->withBaseUri('api.groq.com/openai/v1')     // => https://... (Groq, Together, OpenRouter, DeepSeek, …)
  ```
- **A plaintext local server MUST include `http://`.** Without it you get `https://localhost:8000` and the connection fails:
  ```php
  ->withBaseUri('http://localhost:8000/v1')   // correct — scheme is respected verbatim
  ->withBaseUri('localhost:8000/v1')          // WRONG — becomes https://localhost:8000/v1/ → TLS error
  ```

Include the `/v1` (or the endpoint's equivalent) path segment; `withBaseUri` does not add it. Do **not** include a trailing slash.

> Azure OpenAI is configured through the same factory (deployment baked into the base URI, `api-key` header, `api-version` query param) — see `shared/endpoints.md`.

> Keep the model id in one place — `$model = getenv('MODEL') ?: 'gpt-4o';` — so switching endpoints is a config change. Discover with `$client->models()->list()`; see `shared/models.md`.

## Client Configuration

The factory has no built-in `timeout`/`retries` options — those live on the **Guzzle client you inject**. This differs from the Python/TS SDKs.

```php
use OpenAI;
use GuzzleHttp\Client as Guzzle;

$client = OpenAI::factory()
    ->withApiKey(getenv('OPENAI_API_KEY') ?: 'not-needed')
    ->withBaseUri('http://localhost:8000/v1')
    ->withOrganization('org-...')                  // optional, OpenAI only
    ->withProject('proj_...')                      // optional, OpenAI only
    ->withHttpHeader('X-Title', 'my-app')          // some gateways need extra headers (e.g. OpenRouter)
    ->withQueryParam('api-version', '2024-10-21')  // used by Azure
    ->withHttpClient(new Guzzle([
        'timeout' => 60,          // SECONDS — total request timeout (raise/disable for streaming)
        'connect_timeout' => 10,
    ]))
    ->make();
```

There is **no automatic retry** — wrap calls yourself or add a Guzzle retry middleware (retry 408/409/429/5xx + connection errors). For long streams, set a generous or disabled `timeout` (see `streaming.md`).

## Basic Chat Request

```php
$model = getenv('MODEL') ?: 'gpt-4o';   // or whatever the endpoint serves — discover via models()->list()

$response = $client->chat()->create([
    'model' => $model,
    'messages' => [
        ['role' => 'system', 'content' => 'You are a helpful assistant.'],
        ['role' => 'user', 'content' => 'What is the capital of France?'],
    ],
    'max_tokens' => 1024,
]);

echo $response->choices[0]->message->content;
echo $response->choices[0]->finishReason;          // 'stop' | 'length' | 'tool_calls' | 'content_filter'
echo $response->usage->promptTokens;
echo $response->usage->completionTokens;
echo $response->usage->totalTokens;
```

Response objects use **camelCase accessors** (`finishReason`, `promptTokens`) even though the wire JSON is snake_case. Every response also has `->toArray()` for the raw shape. The API is **stateless** — resend the full `messages` list each turn (append the assistant reply and the next user message).

## System / Developer Prompts

`['role' => 'system', 'content' => '...']` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `['role' => 'developer', ...]` (`system` is still accepted and mapped) — keep `system` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Pass an `image_url` content part — a hosted URL or an inline `data:` URL:

```php
$b64 = base64_encode(file_get_contents('image.png'));

$response = $client->chat()->create([
    'model' => $model,
    'messages' => [[
        'role' => 'user',
        'content' => [
            ['type' => 'text', 'text' => "What's in this image?"],
            ['type' => 'image_url', 'image_url' => ['url' => "data:image/png;base64,{$b64}"]],
            // or a hosted URL:
            // ['type' => 'image_url', 'image_url' => ['url' => 'https://example.com/x.png']],
        ],
    ]],
]);
```

## Structured Outputs

`openai-php/client` has **no typed/`parse` helper** — you pass `response_format` through and decode the string yourself. Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must also tell the model to produce JSON.

```php
$response = $client->chat()->create([
    'model' => $model,
    'messages' => [['role' => 'user', 'content' => 'Return {"title":..,"year":..} as JSON for the movie Alien.']],
    'response_format' => ['type' => 'json_object'],
]);
$data = json_decode($response->choices[0]->message->content, true);
```

**Strict schema (OpenAI + newer servers only):** schema-guaranteed output.

```php
$response = $client->chat()->create([
    'model' => $model,
    'messages' => [['role' => 'user', 'content' => 'Extract the movie: Alien (1979).']],
    'response_format' => [
        'type' => 'json_schema',
        'json_schema' => [
            'name' => 'movie',
            'strict' => true,
            'schema' => [
                'type' => 'object',
                'properties' => [
                    'title' => ['type' => 'string'],
                    'year'  => ['type' => 'integer'],
                ],
                'required' => ['title', 'year'],
                'additionalProperties' => false,
            ],
        ],
    ],
]);
$movie = json_decode($response->choices[0]->message->content, true);
```

`json_schema` is **not universal** — many compat servers 400 on it (or ignore `strict`); fall back to JSON mode + `json_decode` + your own validation. This SDK exposes **no dedicated `refusal` accessor**, so a safety refusal shows up as ordinary `content` — decode defensively.

## Reasoning Models

```php
$response = $client->chat()->create([
    'model' => getenv('REASONING_MODEL') ?: 'o4-mini',   // a reasoning model the endpoint serves
    'messages' => [['role' => 'user', 'content' => 'Prove there are infinitely many primes.']],
    'reasoning_effort' => 'medium',        // 'low' | 'medium' | 'high' (OpenAI); may 400 elsewhere
    'max_completion_tokens' => 4096,       // NOT max_tokens on OpenAI reasoning models
    // do NOT pass temperature/top_p — reasoning models reject/ignore them
]);

echo $response->choices[0]->message->content;

// DeepSeek-style reasoner exposes chain-of-thought here (strip before echoing history):
echo $response->choices[0]->message->reasoningContent ?? '';
// OpenAI's hidden reasoning-token count is under usage.completion_tokens_details.reasoning_tokens on the wire;
// read via $response->usage->toArray() if your SDK version doesn't expose a typed accessor.
```

See `shared/reasoning-models.md`.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```php
$response = $client->embeddings()->create([
    'model' => 'text-embedding-3-small',
    'input' => ['hello', 'world'],
]);

$vectors = array_map(fn ($e) => $e->embedding, $response->embeddings);  // array<array<float>>
echo $response->usage->promptTokens;
```

## Model Discovery

```php
foreach ($client->models()->list()->data as $m) {
    echo $m->id . "\n";
}
```

Don't hardcode or assume model ids/prices — the set depends on the endpoint. See `shared/models.md`.

## Multi-Turn Conversations

```php
$messages = [['role' => 'system', 'content' => 'You are concise.']];

$send = function (string $userText) use (&$messages, $client, $model): string {
    $messages[] = ['role' => 'user', 'content' => $userText];
    $response = $client->chat()->create([
        'model' => $model,
        'messages' => $messages,
        'max_tokens' => 1024,
    ]);
    $reply = $response->choices[0]->message->content ?? '';
    $messages[] = ['role' => 'assistant', 'content' => $reply];
    return $reply;
};

$send('My name is Alice.');
$send("What's my name?");   // remembers because full history is resent
```

## Error Handling

This SDK does **not** have one exception class per HTTP status (unlike the Python/TS SDKs). Classify via the fields on `ErrorException`.

```php
use OpenAI\Exceptions\ErrorException;
use OpenAI\Exceptions\TransporterException;
use OpenAI\Exceptions\UnserializableResponse;

try {
    $response = $client->chat()->create(['model' => $model, 'messages' => $messages]);
} catch (ErrorException $e) {
    // The endpoint returned a JSON error body (4xx/5xx)
    $e->getErrorMessage();   // human-readable message, string
    $e->getErrorType();      // 'invalid_request_error' | 'insufficient_quota' | ... | null
    $e->getErrorCode();      // 'model_not_found' | 'rate_limit_exceeded' | ... — string|int|null
    $e->getStatusCode();     // HTTP status, int
    // e.g. 404 + code 'model_not_found' => unknown model or the route isn't implemented on this endpoint
} catch (TransporterException $e) {
    // Network/transport failure — server unreachable, DNS, TLS, timeout.
    // Check withBaseUri (did you include http:// for a local server?) and that the server is up.
} catch (UnserializableResponse $e) {
    // Body wasn't valid JSON — common when a misconfigured compat server returns HTML/plain text.
}
```

Full status/code table and retry guidance: `shared/error-codes.md`.

---

## Portability caveats

- **`withBaseUri` scheme:** no scheme ⇒ `https://`; a local plaintext server needs an explicit `http://`.
- **Tool-call arguments are a JSON string** — always `json_decode(...)` them (see `tool-use.md`).
- **`json_schema` / strict, `tool_choice: required` / named forcing, `parallel_tool_calls`** are OpenAI-ish and not universal — many local/gateway servers ignore or 400 on them.
- **Reasoning models** use `max_completion_tokens` (not `max_tokens`) and reject `temperature`/`top_p`.
- **Streamed usage** (`stream_options.include_usage`) is honored by OpenAI and many servers but ignored by some.
- **No built-in retries/timeout config** — configure via the injected Guzzle client.

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
