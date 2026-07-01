# OpenAI API — Java (`com.openai:openai-java`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set `baseUrl`. Kotlin and Scala use this same SDK (call the Java builders from those languages). See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

## Installation

The version drifts — check the latest on [github.com/openai/openai-java](https://github.com/openai/openai-java) or Maven Central. `4.41.0` is used here as a placeholder.

Maven:

```xml
<dependency>
    <groupId>com.openai</groupId>
    <artifactId>openai-java</artifactId>
    <version>4.41.0</version>
</dependency>
```

Gradle:

```groovy
implementation("com.openai:openai-java:4.41.0")
```

## Client Initialization

```java
import com.openai.client.OpenAIClient;
import com.openai.client.okhttp.OpenAIOkHttpClient;

// Any OpenAI-compatible endpoint — the lines that make this portable.
// Local servers (vLLM / llama.cpp / LM Studio / Ollama / gateways) ignore the
// key, but it must still be NON-EMPTY — pass a placeholder.
OpenAIClient client = OpenAIOkHttpClient.builder()
    .apiKey(System.getenv().getOrDefault("OPENAI_API_KEY", "not-needed"))
    .baseUrl("http://localhost:8000/v1")
    .build();

// OpenAI proper — reads OPENAI_API_KEY and OPENAI_BASE_URL (plus OPENAI_ORG_ID /
// OPENAI_PROJECT_ID) from the environment.
OpenAIClient env = OpenAIOkHttpClient.fromEnv();
```

Async client (same builder surface, `CompletableFuture`-based results):

```java
import com.openai.client.OpenAIClientAsync;
import com.openai.client.okhttp.OpenAIOkHttpClientAsync;

OpenAIClientAsync async = OpenAIOkHttpClientAsync.builder()
    .apiKey("not-needed")
    .baseUrl("http://localhost:8000/v1")
    .build();
```

Azure OpenAI is reached with the same client — set the Azure base URL and key (env `OPENAI_BASE_URL` + `AZURE_OPENAI_KEY`), or use Entra ID via `azure-identity`:

```java
import com.openai.credential.BearerTokenCredential;

OpenAIClient azure = OpenAIOkHttpClient.builder()
    .baseUrl("https://<resource>.openai.azure.com/openai/v1")  // deployment name is the model
    .credential(BearerTokenCredential.create(() -> tokenSupplier.get()))  // or .apiKey("<azure-key>")
    .build();
```

> Keep the model id in one place so switching endpoints is a config change. Discover ids with the models endpoint (below).
>
> ```java
> static final String MODEL = System.getenv().getOrDefault("MODEL", "gpt-4o");
> ```

## Client Configuration

```java
import java.time.Duration;

OpenAIClient client = OpenAIOkHttpClient.builder()
    .apiKey("not-needed")
    .baseUrl("http://localhost:8000/v1")
    .timeout(Duration.ofSeconds(60))   // a Duration (SDK default is 10 min)
    .maxRetries(3)                     // default 2; retries 408/409/429/5xx + connection errors; 0 disables
    .putHeader("X-Title", "my-app")    // some gateways need extra headers (OpenRouter, org/project)
    .build();
```

Per-request overrides go through `RequestOptions` without mutating the client:

```java
import com.openai.core.RequestOptions;

client.chat().completions().create(params, RequestOptions.builder()
    .timeout(Duration.ofSeconds(5))
    .build());
```

## Basic Chat Request

```java
import com.openai.models.chat.completions.ChatCompletion;
import com.openai.models.chat.completions.ChatCompletionCreateParams;

ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model(MODEL)                       // String overload — accepts ANY endpoint's model id
    .addSystemMessage("You are a helpful assistant.")
    .addUserMessage("What is the capital of France?")
    .maxCompletionTokens(1024)          // reasoning-safe successor to the deprecated maxTokens()
    .build();

ChatCompletion completion = client.chat().completions().create(params);

ChatCompletion.Choice choice = completion.choices().get(0);
choice.message().content().ifPresent(System.out::println);   // content() is Optional<String>
System.out.println(choice.finishReason());   // FinishReason enum: STOP | LENGTH | TOOL_CALLS | CONTENT_FILTER
completion.usage().ifPresent(u ->
    System.out.println(u.promptTokens() + " + " + u.completionTokens() + " = " + u.totalTokens()));
```

There are two model setters: `.model(ChatModel.GPT_4O_MINI)` (the type-safe enum, for OpenAI's own models) and **`.model(String)`** (any string — use this for compatible endpoints whose model ids the enum doesn't know). Prefer the String overload for portability.

The API is **stateless** — resend the full message list each turn (append the assistant reply and the next user message). Reusing a `ChatCompletionCreateParams.Builder` and calling `.addMessage(...)` between requests is the idiomatic way to accumulate history (see Multi-Turn below).

## System / Developer Prompts

`.addSystemMessage(...)` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `.addDeveloperMessage(...)` (`system` is still accepted and mapped) — keep `system` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Build a mixed content-part list — a hosted URL or an inline `data:` URL:

```java
import com.openai.models.chat.completions.ChatCompletionContentPart;
import com.openai.models.chat.completions.ChatCompletionContentPartImage;
import com.openai.models.chat.completions.ChatCompletionContentPartText;
import java.util.Base64;
import java.util.List;

String dataUrl = "data:image/png;base64," + Base64.getEncoder().encodeToString(imageBytes);

ChatCompletionContentPart text = ChatCompletionContentPart.ofText(
    ChatCompletionContentPartText.builder().text("What's in this image?").build());
ChatCompletionContentPart image = ChatCompletionContentPart.ofImageUrl(
    ChatCompletionContentPartImage.builder()
        .imageUrl(ChatCompletionContentPartImage.ImageUrl.builder()
            .url(dataUrl)   // or a hosted https URL
            .build())
        .build());

ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .maxCompletionTokens(1024)
    .addUserMessageOfArrayOfContentParts(List.of(text, image))
    .build();
```

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must also tell the model to produce JSON.

```java
import com.openai.models.ResponseFormatJsonObject;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .addUserMessage("Return {\"title\":..,\"year\":..} as JSON for the movie Alien.")
    .responseFormat(ResponseFormatJsonObject.builder().build())
    .build();

String json = client.chat().completions().create(params)
    .choices().get(0).message().content().orElseThrow();
JsonNode data = new ObjectMapper().readTree(json);
```

**Strict schema via a class (OpenAI + newer servers):** typed, schema-guaranteed. Passing a class to `.responseFormat(...)` returns a typed `StructuredChatCompletionCreateParams<T>`, and `message().content()` then deserializes to `T`:

```java
import com.openai.models.chat.completions.StructuredChatCompletionCreateParams;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

public static class Movie {
    @JsonPropertyDescription("The movie title") public String title;
    public int year;
}

StructuredChatCompletionCreateParams<Movie> params = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .addUserMessage("Extract the movie: Alien (1979).")
    .responseFormat(Movie.class)   // derives a strict json_schema from the class
    .build();

var msg = client.chat().completions().create(params).choices().get(0).message();
msg.content().ifPresent(movie -> System.out.println(movie.title() + " / " + movie.year())); // typed Movie
msg.refusal().ifPresent(r -> System.out.println("refused: " + r));  // safety refusal comes back here
```

The class-based helper targets OpenAI strict `json_schema` (Jackson + Swagger `@Schema`/`@ArraySchema` annotations shape the schema). Use it only on endpoints that support `json_schema`; otherwise use JSON mode + parse + validate. For a hand-written schema, build `ResponseFormatJsonSchema.builder().jsonSchema(JsonSchema.builder().name(...).schema(...).build()).build()` instead.

## Reasoning Models

```java
import com.openai.models.ReasoningEffort;

ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model("o4-mini")                    // a reasoning model the endpoint serves
    .addUserMessage("Prove there are infinitely many primes.")
    .reasoningEffort(ReasoningEffort.MEDIUM)   // NONE | MINIMAL | LOW | MEDIUM | HIGH (OpenAI); may 400 elsewhere
    .maxCompletionTokens(4096)           // NOT maxTokens on reasoning models
    // do NOT set temperature/topP — reasoning models reject/ignore them
    .build();

ChatCompletion completion = client.chat().completions().create(params);
completion.choices().get(0).message().content().ifPresent(System.out::println);
completion.usage().flatMap(u -> u.completionTokensDetails())
    .flatMap(d -> d.reasoningTokens())    // hidden reasoning count (OpenAI)
    .ifPresent(n -> System.out.println("reasoning tokens: " + n));
```

See `shared/reasoning-models.md`.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).

```java
import com.openai.models.embeddings.EmbeddingCreateParams;

EmbeddingCreateParams params = EmbeddingCreateParams.builder()
    .model("text-embedding-3-small")     // String overload works for compatible endpoints too
    .inputOfArrayOfStrings(List.of("hello", "world"))
    .build();

var response = client.embeddings().create(params);
response.data().forEach(e -> System.out.println(e.embedding().size()));   // List<Float> per input
```

## Model Discovery

```java
client.models().list().autoPager().forEach(m -> System.out.println(m.id()));
```

See `shared/models.md`.

## Multi-Turn Conversations

Reuse the builder and append messages — `.addMessage(assistantMessage)` accepts the response message verbatim (carrying any tool calls):

```java
import com.openai.models.chat.completions.ChatCompletionMessage;

ChatCompletionCreateParams.Builder convo = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .maxCompletionTokens(1024)
    .addSystemMessage("You are concise.");

convo.addUserMessage("My name is Alice.");
ChatCompletionMessage a1 = client.chat().completions().create(convo.build()).choices().get(0).message();
convo.addMessage(a1);

convo.addUserMessage("What's my name?");   // remembers — full history is resent
ChatCompletionMessage a2 = client.chat().completions().create(convo.build()).choices().get(0).message();
a2.content().ifPresent(System.out::println);
```

## Error Handling

```java
import com.openai.errors.BadRequestException;
import com.openai.errors.UnauthorizedException;
import com.openai.errors.NotFoundException;
import com.openai.errors.RateLimitException;
import com.openai.errors.InternalServerException;
import com.openai.errors.OpenAIServiceException;   // base for any non-2xx status
import com.openai.errors.OpenAIException;           // base for everything (incl. transport errors)

try {
    client.chat().completions().create(params);
} catch (NotFoundException e) {
    System.out.println("Unknown model, or this endpoint doesn't implement the route");
} catch (UnauthorizedException e) {
    System.out.println("Bad API key");
} catch (RateLimitException e) {
    System.out.println("Rate limited; back off and retry — status " + e.statusCode());
} catch (BadRequestException e) {
    System.out.println("Bad request (maybe an unsupported feature on this endpoint): " + e.getMessage());
} catch (InternalServerException e) {
    System.out.println("Server error, retry later");
} catch (OpenAIServiceException e) {
    System.out.println("Other API error: " + e.statusCode());
} catch (OpenAIException e) {
    System.out.println("Network/transport error — check baseUrl and that the server is up");
}
```

Other typed subclasses: `PermissionDeniedException` (403), `UnprocessableEntityException` (422). Full class table and retry guidance: `shared/error-codes.md`.

## Async

```java
OpenAIClientAsync async = OpenAIOkHttpClientAsync.fromEnv();

async.chat().completions().create(params)
    .thenAccept(c -> c.choices().get(0).message().content().ifPresent(System.out::println))
    .join();
```

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
