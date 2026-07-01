# OpenAI API — C# / .NET (`OpenAI`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set `OpenAIClientOptions.Endpoint`. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

Uses the **official** OpenAI .NET SDK ([github.com/openai/openai-dotnet](https://github.com/openai/openai-dotnet)), package `OpenAI` (verified against 2.12.0). It is built on `System.ClientModel`, so the credential type is `ApiKeyCredential` and errors surface as `ClientResultException` — both from `System.ClientModel`, not Azure.Core.

## Installation

```bash
dotnet add package OpenAI
# Azure only (built on the same types): dotnet add package Azure.AI.OpenAI
```

Namespaces: `OpenAI` (`OpenAIClient`, `OpenAIClientOptions`), `OpenAI.Chat` (`ChatClient` and message/completion types), `OpenAI.Embeddings` (`EmbeddingClient`), `OpenAI.Models` (`OpenAIModelClient`). `ApiKeyCredential`/`ClientResultException` live in `System.ClientModel`.

## Client Initialization

The one construction that makes this portable — point the client at a local/compatible endpoint:

```csharp
using System;
using System.ClientModel;
using OpenAI;
using OpenAI.Chat;

// Any OpenAI-compatible endpoint (vLLM / llama.cpp / LM Studio / Ollama / a gateway).
// Local servers IGNORE the key, but the SDK still requires a NON-EMPTY string — use a placeholder.
string apiKey = Environment.GetEnvironmentVariable("OPENAI_API_KEY") ?? "not-needed";
OpenAIClient openai = new(
    new ApiKeyCredential(apiKey),
    new OpenAIClientOptions { Endpoint = new Uri("http://localhost:8000/v1") });

// Sub-clients come off the aggregate client (one place for chat + embeddings + models):
ChatClient client = openai.GetChatClient(model);          // model set below
```

For OpenAI proper you can skip the aggregate client and build a `ChatClient` directly:

```csharp
// OpenAI proper — omit Endpoint to hit https://api.openai.com/v1
ChatClient client = new(model, Environment.GetEnvironmentVariable("OPENAI_API_KEY"));

// Same ChatClient against a custom endpoint, without the aggregate client:
ChatClient client = new(
    model,
    new ApiKeyCredential(apiKey),
    new OpenAIClientOptions { Endpoint = new Uri("http://localhost:8000/v1") });
```

### Azure OpenAI

Azure is a distinct client (`Azure.AI.OpenAI`); you pass a **deployment name** where the model id would go.

```csharp
using System;
using System.ClientModel;
using Azure.AI.OpenAI;
using OpenAI.Chat;

AzureOpenAIClient azure = new(
    new Uri("https://<resource>.openai.azure.com"),
    new ApiKeyCredential(Environment.GetEnvironmentVariable("AZURE_OPENAI_API_KEY")!));
ChatClient client = azure.GetChatClient("<deployment-name>");   // NOT a model id
```

- **api-version**: pick it via the options constructor — `new AzureOpenAIClientOptions(AzureOpenAIClientOptions.ServiceVersion.V2024_10_21)` (enum members are dated, e.g. `V2025_04_01_Preview`). Omitting it defaults to a recent version.
- **Entra ID** instead of a key: pass a `TokenCredential`, e.g. `new AzureOpenAIClient(uri, new DefaultAzureCredential())` (`Azure.Identity`).
- The current v2.x client takes `ApiKeyCredential` (System.ClientModel) or a `TokenCredential`. The **old** `1.0.0-beta` package used `AzureKeyCredential` — if you see that, you're on the legacy API.

> Keep the model id in **one place** so switching endpoints is a config change; discover the exact id from the endpoint (see Model Discovery below), don't hardcode a remembered name:
> ```csharp
> string model = Environment.GetEnvironmentVariable("MODEL") ?? "gpt-4o";  // whatever the endpoint serves
> ```
> This skill deliberately names no current OpenAI model/price as fact — they drift. See `shared/models.md`.

## Client Configuration

```csharp
OpenAIClientOptions options = new()
{
    Endpoint = new Uri("http://localhost:8000/v1"),
    OrganizationId = "org-…",     // OpenAI org/project scoping (optional)
    ProjectId = "proj-…",
    // NetworkTimeout / RetryPolicy are inherited from System.ClientModel's
    // ClientPipelineOptions base (e.g. NetworkTimeout = TimeSpan.FromSeconds(60)).
    // The pipeline auto-retries 408/409/429/5xx + connection errors by default.
};
```

For gateway-specific auth headers (OpenRouter `X-Title`, extra bearer, etc.), add a pipeline policy via the options' `AddPolicy(...)` — check the `ClientPipelineOptions` surface in `System.ClientModel` for the exact overload before relying on it.

## Basic Chat Request

```csharp
using OpenAI.Chat;

ChatCompletion completion = client.CompleteChat(
    new SystemChatMessage("You are a helpful assistant."),
    new UserChatMessage("What is the capital of France?"));

Console.WriteLine(completion.Content[0].Text);
Console.WriteLine(completion.FinishReason);   // ChatFinishReason: Stop | Length | ToolCalls | ContentFilter
ChatTokenUsage usage = completion.Usage;
Console.WriteLine($"{usage.InputTokenCount} in / {usage.OutputTokenCount} out / {usage.TotalTokenCount} total");
```

To pass request options (token cap, temperature, tools, response format) use the overload that takes a message list plus `ChatCompletionOptions`:

```csharp
List<ChatMessage> messages =
[
    new SystemChatMessage("You are a helpful assistant."),
    new UserChatMessage("What is the capital of France?"),
];
ChatCompletionOptions opts = new() { MaxOutputTokenCount = 1024, Temperature = 0.7f };
ChatCompletion completion = client.CompleteChat(messages, opts);
```

- `completion.Content` is a `ChatMessageContent` (a list of parts). A normal text reply is `Content[0].Text`. When `FinishReason == ChatFinishReason.ToolCalls`, `Content` may be empty — guard before indexing.
- Token counts are `InputTokenCount` / `OutputTokenCount` / `TotalTokenCount` (not `prompt_tokens`-style names).
- `CompleteChat` returns `ClientResult<ChatCompletion>`, which converts implicitly to `ChatCompletion` (the examples rely on that).

The API is **stateless** — resend the full message list each turn (append the assistant reply, then the next user message). See Multi-Turn below.

## System / Developer Prompts

`new SystemChatMessage("…")` first is portable everywhere. Newer OpenAI **reasoning** models prefer `new DeveloperChatMessage("…")` (`system` is still accepted and mapped). Keep `SystemChatMessage` for portability across compatible endpoints — non-OpenAI servers may not recognize the developer role.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Build a `UserChatMessage` from content parts — a hosted URL or inline image bytes:

```csharp
byte[] bytes = File.ReadAllBytes("image.png");
UserChatMessage msg = new(
    ChatMessageContentPart.CreateTextPart("What's in this image?"),
    ChatMessageContentPart.CreateImagePart(BinaryData.FromBytes(bytes), "image/png"));
    // or a hosted URL:
    // ChatMessageContentPart.CreateImagePart(new Uri("https://example.com/x.png")));

ChatCompletion completion = client.CompleteChat(msg);
```

`CreateImagePart` takes an optional `ChatImageDetailLevel` (`Auto` / `Low` / `High`).

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`). Both are set on `ChatCompletionOptions.ResponseFormat`.

**JSON mode (portable):** valid JSON, no schema guarantee — you must also instruct the model to produce JSON.

```csharp
ChatCompletionOptions opts = new() { ResponseFormat = ChatResponseFormat.CreateJsonObjectFormat() };
ChatCompletion completion = client.CompleteChat(
    [new UserChatMessage("Return {\"title\":..,\"year\":..} as JSON for the movie Alien.")], opts);
using JsonDocument doc = JsonDocument.Parse(completion.Content[0].Text);
```

**Strict JSON schema (OpenAI + newer servers):** schema-guaranteed. The schema is passed as `BinaryData`; there is no Pydantic/Zod-style typed helper in the .NET SDK — you supply the raw JSON Schema and deserialize yourself.

```csharp
ChatCompletionOptions opts = new()
{
    ResponseFormat = ChatResponseFormat.CreateJsonSchemaFormat(
        jsonSchemaFormatName: "movie",
        jsonSchema: BinaryData.FromString("""
        {
          "type": "object",
          "properties": { "title": { "type": "string" }, "year": { "type": "integer" } },
          "required": ["title", "year"],
          "additionalProperties": false
        }
        """),
        jsonSchemaIsStrict: true),
};
ChatCompletion completion = client.CompleteChat([new UserChatMessage("Extract: Alien (1979).")], opts);

if (completion.Refusal is { Length: > 0 } refusal)      // a safety refusal comes back here
{
    Console.WriteLine($"refused: {refusal}");
}
else
{
    using JsonDocument doc = JsonDocument.Parse(completion.Content[0].Text);
    // ... read doc.RootElement
}
```

`CreateJsonSchemaFormat` (strict) targets OpenAI's `json_schema` — use it only on endpoints that support it (recent vLLM/TGI, OpenAI). Elsewhere it 400/422s; degrade to `CreateJsonObjectFormat()` + prompt + client-side validation, or the forced-tool fallback in `tool-use.md`.

## Reasoning Models

```csharp
ChatCompletionOptions opts = new()
{
    ReasoningEffortLevel = ChatReasoningEffortLevel.Medium,   // Low | Medium | High | Minimal (OpenAI); may 400 elsewhere
    MaxOutputTokenCount = 4096,                               // hidden reasoning counts against this — set it generously
    // do NOT set Temperature/TopP — reasoning models reject/ignore them
};
ChatClient reasoner = openai.GetChatClient("o4-mini");        // a reasoning model the endpoint serves
ChatCompletion completion = reasoner.CompleteChat([new UserChatMessage("Prove there are infinitely many primes.")], opts);

Console.WriteLine(completion.Content[0].Text);
Console.WriteLine(completion.Usage.OutputTokenDetails.ReasoningTokenCount);  // hidden reasoning count (OpenAI)
```

On OpenAI, the chain of thought is not returned — only the count. Portability caveats (some servers use `max_tokens`, expose `reasoning_content`, or reject `reasoning_effort`) are in `shared/reasoning-models.md`.

## Embeddings

A separate client/model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```csharp
using OpenAI.Embeddings;

EmbeddingClient embeddings = openai.GetEmbeddingClient("text-embedding-3-small");
// or: new EmbeddingClient("text-embedding-3-small", apiKey);

OpenAIEmbeddingCollection result = embeddings.GenerateEmbeddings(["hello", "world"]);
foreach (OpenAIEmbedding e in result)
{
    ReadOnlyMemory<float> vector = e.ToFloats();
}
Console.WriteLine(result.Usage.InputTokenCount);
// Single input: OpenAIEmbedding one = embeddings.GenerateEmbedding("hello");
// Reduce dimensions: new EmbeddingGenerationOptions { Dimensions = 512 }
```

## Model Discovery

```csharp
using OpenAI.Models;

OpenAIModelClient models = openai.GetOpenAIModelClient();   // or: new OpenAIModelClient(apiKey)
foreach (OpenAIModel m in models.GetModels().Value)
{
    Console.WriteLine($"{m.Id}  ({m.OwnedBy})");
}
```

Use the exact id the endpoint returns. `GetModels()` returns `ClientResult<OpenAIModelCollection>`; `.Value` is the collection. Async: `GetModelsAsync()`.

## Multi-Turn Conversations

```csharp
List<ChatMessage> messages = [ new SystemChatMessage("You are concise.") ];

async Task<string> Send(string userText)
{
    messages.Add(new UserChatMessage(userText));
    ChatCompletion completion = await client.CompleteChatAsync(messages);
    string reply = completion.Content[0].Text;
    messages.Add(new AssistantChatMessage(completion));   // echo the assistant turn verbatim
    return reply;
}

await Send("My name is Alice.");
await Send("What's my name?");   // remembers because full history is resent
```

`new AssistantChatMessage(completion)` reconstructs the assistant turn from a `ChatCompletion` (and carries any tool calls) — no manual block-by-block rebuild needed.

## Error Handling

Failures surface as `ClientResultException` (from `System.ClientModel`); inspect `.Status` (the HTTP status). The message carries the response body.

```csharp
using System.ClientModel;

try
{
    ChatCompletion completion = client.CompleteChat(messages, opts);
}
catch (ClientResultException e)
{
    switch (e.Status)
    {
        case 401: Console.WriteLine("Bad API key"); break;
        case 404: Console.WriteLine("Unknown model, or this endpoint doesn't implement the route"); break;
        case 400:
        case 422: Console.WriteLine($"Bad request — maybe an unsupported feature on this endpoint: {e.Message}"); break;
        case 429: Console.WriteLine("Rate limited; back off (honor retry-after)"); break;
        case >= 500: Console.WriteLine("Server error, retry later"); break;
        default:   Console.WriteLine($"API error {e.Status}: {e.Message}"); break;
    }
}
// Wrong Endpoint / server down surfaces as a connection failure before a status is set.
```

The pipeline already retries `408/409/429/5xx` + connection errors. Non-OpenAI endpoints may not return the standard error envelope — rely on `.Status` and the raw message, not on a parsed `code`/`type`. Full guidance: `shared/error-codes.md`.

## Async

Every call has an `…Async` variant returning `Task<…>`:

```csharp
ChatCompletion completion = await client.CompleteChatAsync(
    [new UserChatMessage("Hi")]);
Console.WriteLine(completion.Content[0].Text);
```

## Portability caveats

Features vary by endpoint (`shared/compatibility.md`): strict `json_schema`, `ToolChoice` forcing/`Required`, parallel tool calls, `ReasoningEffortLevel`, and streamed usage are **not universal**. Tool-call arguments always arrive as JSON to parse (`ChatToolCall.FunctionArguments` is `BinaryData`). Reasoning models use `MaxOutputTokenCount` (the wire `max_completion_tokens`), and hidden reasoning tokens count against it. Degrade gracefully when a 400/422 signals an unsupported feature.

---

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
