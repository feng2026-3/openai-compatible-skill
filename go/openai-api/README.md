# OpenAI API — Go (`github.com/openai/openai-go`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set a base URL. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

> Targets the official SDK **`github.com/openai/openai-go/v3`** (module path includes `/v3`). The parameter style is the current one: plain values plus `openai.Int()` / `openai.String()` / `openai.Bool()` helpers (which return `param.Opt[...]`) and `option.With…` for client config. The old `openai.F(...)` wrapper is gone — do not use it.

## Installation

```bash
go get github.com/openai/openai-go/v3
```

```go
import (
    "github.com/openai/openai-go/v3"
    "github.com/openai/openai-go/v3/option"
)
```

## Client Initialization

`openai.NewClient(...)` returns a **value** `openai.Client` (not a pointer). Pass it around by value; the service fields inside are cheap handles.

```go
// Any OpenAI-compatible endpoint — the lines that make this portable
client := openai.NewClient(
    option.WithBaseURL("http://localhost:8000/v1"),         // vLLM / llama.cpp / LM Studio / Ollama / gateway
    option.WithAPIKey(cmp.Or(os.Getenv("OPENAI_API_KEY"), "not-needed")), // local servers ignore it, but it MUST be non-empty
)

// OpenAI proper — reads OPENAI_API_KEY (and OPENAI_BASE_URL if set) from the environment
client := openai.NewClient()
```

Local servers do not check the key, but the SDK still requires a **non-empty** API key — pass a placeholder like `"not-needed"`. The SDK reads `OPENAI_API_KEY` and `OPENAI_BASE_URL` from the environment when the matching option is omitted.

Azure OpenAI uses the `azure` subpackage instead of a raw base URL (deployment name as model, api-version required):

```go
import "github.com/openai/openai-go/v3/azure"

client := openai.NewClient(
    azure.WithEndpoint("https://<res>.openai.azure.com", "2024-10-21"),
    azure.WithAPIKeyCredential(os.Getenv("AZURE_OPENAI_API_KEY")),
)
```

> Keep the model id in one place — `model := cmp.Or(os.Getenv("MODEL"), "gpt-4o")` — so switching endpoints is a config change, not a code change. `ChatModel` is a string alias, so a plain `string` assigns to the `Model` field directly. Discover ids with the models endpoint (below); do not hard-code a provider's current model names. See `shared/models.md`.

## Client Configuration

```go
client := openai.NewClient(
    option.WithBaseURL("http://localhost:8000/v1"),
    option.WithAPIKey("not-needed"),
    option.WithRequestTimeout(60*time.Second), // a time.Duration (per-request deadline)
    option.WithMaxRetries(3),                   // default 2; retries 408/409/429/5xx + connection errors; 0 disables
    option.WithHeader("X-Title", "my-app"),     // some gateways need extra headers (OpenRouter, org/project)
)
```

Every request method takes trailing `option.RequestOption` args, so you can override per call without rebuilding the client:

```go
resp, err := client.Chat.Completions.New(ctx, params,
    option.WithRequestTimeout(5*time.Second))
```

For a proxy or custom transport, pass `option.WithHTTPClient(&http.Client{...})`.

## Basic Chat Request

```go
model := cmp.Or(os.Getenv("MODEL"), "gpt-4o") // or whatever the endpoint serves — discover via Models.List

resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model: model,
    Messages: []openai.ChatCompletionMessageParamUnion{
        openai.SystemMessage("You are a helpful assistant."),
        openai.UserMessage("What is the capital of France?"),
    },
    MaxTokens: openai.Int(1024),
})
if err != nil {
    log.Fatal(err)
}

fmt.Println(resp.Choices[0].Message.Content)
fmt.Println(resp.Choices[0].FinishReason) // "stop" | "length" | "tool_calls" | "content_filter"
fmt.Println(resp.Usage.PromptTokens, resp.Usage.CompletionTokens, resp.Usage.TotalTokens)
```

The API is **stateless** — resend the full `Messages` slice each turn (append the assistant reply and the next user message).

## System / Developer Prompts

`openai.SystemMessage("…")` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `openai.DeveloperMessage("…")` (`system` is still accepted and mapped) — keep `SystemMessage` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Build a multi-part user message — `UserMessage` is generic over `string` or `[]openai.ChatCompletionContentPartUnionParam`. Pass a hosted URL or an inline `data:` URL:

```go
raw, _ := os.ReadFile("image.png")
dataURL := "data:image/png;base64," + base64.StdEncoding.EncodeToString(raw)

resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model: model,
    Messages: []openai.ChatCompletionMessageParamUnion{
        openai.UserMessage([]openai.ChatCompletionContentPartUnionParam{
            openai.TextContentPart("What's in this image?"),
            openai.ImageContentPart(openai.ChatCompletionContentPartImageImageURLParam{
                URL: dataURL, // or "https://example.com/x.png"
                // Detail: "low" | "high" | "auto",
            }),
        }),
    },
})
```

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must also tell the model to produce JSON.

```go
resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model: model,
    Messages: []openai.ChatCompletionMessageParamUnion{
        openai.UserMessage(`Return {"title":..,"year":..} as JSON for the movie Alien.`),
    },
    ResponseFormat: openai.ChatCompletionNewParamsResponseFormatUnion{
        OfJSONObject: &openai.ResponseFormatJSONObjectParam{},
    },
})
var data map[string]any
json.Unmarshal([]byte(resp.Choices[0].Message.Content), &data)
```

**Strict schema via `json_schema` (OpenAI + newer servers):** schema-guaranteed. Generate the schema from a struct with `github.com/invopop/jsonschema`:

```go
import "github.com/invopop/jsonschema"

type Movie struct {
    Title string `json:"title" jsonschema_description:"Movie title"`
    Year  int    `json:"year"`
}

func schemaOf[T any]() any {
    r := jsonschema.Reflector{AllowAdditionalProperties: false, DoNotReference: true}
    var v T
    return r.Reflect(v)
}

resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model:    model,
    Messages: []openai.ChatCompletionMessageParamUnion{openai.UserMessage("Extract the movie: Alien (1979).")},
    ResponseFormat: openai.ChatCompletionNewParamsResponseFormatUnion{
        OfJSONSchema: &openai.ResponseFormatJSONSchemaParam{
            JSONSchema: openai.ResponseFormatJSONSchemaJSONSchemaParam{
                Name:   "movie",
                Schema: schemaOf[Movie](),
                Strict: openai.Bool(true),
            },
        },
    },
})

var movie Movie
json.Unmarshal([]byte(resp.Choices[0].Message.Content), &movie)
if r := resp.Choices[0].Message.Refusal; r != "" { // safety refusal comes back here
    fmt.Println("refused:", r)
}
```

`json_schema` is not universal — use it only on endpoints that support it; otherwise use JSON mode + `json.Unmarshal` + validation.

## Reasoning Models

```go
resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model:               "o4-mini", // a reasoning model the endpoint serves
    Messages:            []openai.ChatCompletionMessageParamUnion{openai.UserMessage("Prove there are infinitely many primes.")},
    ReasoningEffort:     openai.ReasoningEffortMedium, // "low" | "medium" | "high" (OpenAI); may 400 elsewhere
    MaxCompletionTokens: openai.Int(4096),             // NOT MaxTokens on OpenAI reasoning models
    // do NOT set Temperature / TopP — reasoning models reject/ignore them
})
fmt.Println(resp.Choices[0].Message.Content)
fmt.Println(resp.Usage.CompletionTokensDetails.ReasoningTokens) // hidden reasoning count (OpenAI)
```

Some endpoints (e.g. DeepSeek reasoner) return a non-standard `reasoning_content` field with no typed accessor — read it from `resp.Choices[0].Message.RawJSON()` and strip it before echoing history. See `shared/reasoning-models.md`.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```go
emb, err := client.Embeddings.New(ctx, openai.EmbeddingNewParams{
    Model: "text-embedding-3-small",
    Input: openai.EmbeddingNewParamsInputUnion{
        OfArrayOfStrings: []string{"hello", "world"},
    },
})
for _, d := range emb.Data {
    _ = d.Embedding // []float64
}
fmt.Println(emb.Usage.PromptTokens)
```

## Model Discovery

```go
page, err := client.Models.List(ctx)
if err != nil {
    log.Fatal(err)
}
for _, m := range page.Data {
    fmt.Println(m.ID)
}
// Or auto-paginate: for it := client.Models.ListAutoPaging(ctx); it.Next(); { fmt.Println(it.Current().ID) }
```

## Multi-Turn Conversations

```go
messages := []openai.ChatCompletionMessageParamUnion{
    openai.SystemMessage("You are concise."),
}

send := func(userText string) (string, error) {
    messages = append(messages, openai.UserMessage(userText))
    resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
        Model: model, Messages: messages, MaxTokens: openai.Int(1024),
    })
    if err != nil {
        return "", err
    }
    // ToParam() converts the response message back into a param for history
    messages = append(messages, resp.Choices[0].Message.ToParam())
    return resp.Choices[0].Message.Content, nil
}

send("My name is Alice.")
send("What's my name?") // remembers because the full history is resent
```

## Error Handling

The SDK returns a single `*openai.Error` (there are no per-status subtypes) — unwrap it with `errors.As` and switch on `StatusCode`:

```go
resp, err := client.Chat.Completions.New(ctx, params)
if err != nil {
    var apierr *openai.Error
    if errors.As(err, &apierr) {
        switch apierr.StatusCode {
        case 401:
            log.Println("bad API key")
        case 404:
            log.Println("unknown model, or this endpoint doesn't implement the route")
        case 429:
            log.Println("rate limited; back off and retry", apierr.Response.Header.Get("retry-after"))
        case 400:
            log.Println("bad request (maybe an unsupported feature on this endpoint):", apierr.Message)
        default:
            if apierr.StatusCode >= 500 {
                log.Println("server error, retry later")
            } else {
                log.Println("API error:", apierr.Message)
            }
        }
    } else {
        log.Println("network error — check base URL and that the server is up:", err)
    }
}
```

`apierr` also exposes `.Code`, `.Type`, `.Param`, the raw `*http.Request`/`*http.Response`, and `apierr.DumpRequest(true)` for debugging. Full class table and retry guidance: `shared/error-codes.md`.

## Concurrency

Go has no async client — the API is synchronous. Run requests concurrently with goroutines, and always pass a `context.Context` (use `context.WithTimeout` / `context.WithCancel`) so in-flight calls can be cancelled. An `openai.Client` value is safe to share across goroutines.

---

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
