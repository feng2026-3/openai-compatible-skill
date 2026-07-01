# Function / Tool Calling — Java

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the Java code.

## Define tools

Build the JSON-schema parameters with `FunctionParameters` — a freeform property bag filled via `putAdditionalProperty` with `JsonValue` values. This raw form is the portable one (works against any endpoint):

```java
import com.openai.core.JsonValue;
import com.openai.models.FunctionDefinition;
import com.openai.models.FunctionParameters;
import com.openai.models.chat.completions.ChatCompletionFunctionTool;
import java.util.List;
import java.util.Map;

ChatCompletionFunctionTool weatherTool = ChatCompletionFunctionTool.builder()
    .function(FunctionDefinition.builder()
        .name("get_weather")
        .description("Get current weather for a city")
        .parameters(FunctionParameters.builder()
            .putAdditionalProperty("type", JsonValue.from("object"))
            .putAdditionalProperty("properties", JsonValue.from(Map.of(
                "location", Map.of("type", "string", "description", "City name"))))
            .putAdditionalProperty("required", JsonValue.from(List.of("location")))
            .putAdditionalProperty("additionalProperties", JsonValue.from(false))
            .build())
        .build())
    .build();
```

## The tool loop (manual — portable)

Reuse a `ChatCompletionCreateParams.Builder` as the running transcript: append the assistant message verbatim with `.addMessage(...)`, then one tool-result message per call, and rebuild for the next request.

```java
import com.openai.models.chat.completions.*;
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;

ObjectMapper JSON = new ObjectMapper();

ChatCompletionCreateParams.Builder builder = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .maxCompletionTokens(1024)
    .addTool(weatherTool)
    // .parallelToolCalls(false)   // OpenAI: force one call at a time
    .addUserMessage("What's the weather in Paris?");

while (true) {
    ChatCompletion completion = client.chat().completions().create(builder.build());
    ChatCompletionMessage message = completion.choices().get(0).message();

    // Append the assistant message verbatim (it carries the tool_calls).
    builder.addMessage(message);

    if (message.toolCalls().isEmpty()) {
        message.content().ifPresent(System.out::println);   // normal answer — done
        break;
    }

    // One tool result per tool_call id — all appended before the next request.
    for (ChatCompletionMessageToolCall call : message.toolCalls().get()) {
        var fn = call.asFunction().function();               // .name(), .arguments()
        String result;
        try {
            JsonNode args = JSON.readTree(fn.arguments());    // arguments is a JSON STRING
            result = dispatch(fn.name(), args);               // your executor
        } catch (Exception e) {
            result = "error: " + e.getMessage();              // still return a result; don't drop it
        }
        builder.addMessage(ChatCompletionToolMessageParam.builder()
            .toolCallId(call.asFunction().id())
            .content(result)
            .build());
    }
}
```

Key points (see `shared/tool-use-concepts.md`):
- `call.asFunction().function().arguments()` is a **JSON string** — always parse it (Jackson `readTree` / `readValue`).
- Every tool-call id needs exactly one matching `ChatCompletionToolMessageParam` with that `toolCallId`, or the next call 400s.
- Parallel calls come as multiple entries in `message.toolCalls()` — loop over all of them. `toolCalls()` returns `Optional<List<…>>`; `.isEmpty()` means the model answered instead of calling a tool.

## Forcing / restricting tool choice

```java
import com.openai.models.chat.completions.ChatCompletionToolChoiceOption;
import com.openai.models.chat.completions.ChatCompletionNamedToolChoice;

// Default when tools are present:
.toolChoice(ChatCompletionToolChoiceOption.ofAuto(ChatCompletionToolChoiceOption.Auto.AUTO))
// Don't call a tool this turn:
.toolChoice(ChatCompletionToolChoiceOption.ofAuto(ChatCompletionToolChoiceOption.Auto.NONE))
// Must call some tool (OpenAI; not universal):
.toolChoice(ChatCompletionToolChoiceOption.ofAuto(ChatCompletionToolChoiceOption.Auto.REQUIRED))
// Force one named function (OpenAI):
.toolChoice(ChatCompletionToolChoiceOption.ofNamedToolChoice(ChatCompletionNamedToolChoice.builder()
    .function(ChatCompletionNamedToolChoice.Function.builder().name("get_weather").build())
    .build()))
```

On endpoints that ignore `REQUIRED`/named forcing, prompt-instruct and check whether `message.toolCalls()` is populated.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `responseFormat`, define one tool whose parameters are your schema, force it, and read the arguments:

```java
ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .addTool(extractTool)   // its FunctionParameters is your output schema
    .toolChoice(ChatCompletionToolChoiceOption.ofNamedToolChoice(ChatCompletionNamedToolChoice.builder()
        .function(ChatCompletionNamedToolChoice.Function.builder().name("extract").build())
        .build()))
    .addUserMessage("...")
    .build();

var call = client.chat().completions().create(params)
    .choices().get(0).message().toolCalls().get().get(0);
JsonNode data = JSON.readTree(call.asFunction().function().arguments());
```

## SDK typed helpers (annotated classes)

Instead of hand-rolling the schema, you can pass an annotated class to `.addTool(...)`; the SDK derives the schema from it, and `function.arguments(YourClass.class)` deserializes the arguments for you:

```java
import com.fasterxml.jackson.annotation.JsonClassDescription;
import com.fasterxml.jackson.annotation.JsonPropertyDescription;

@JsonClassDescription("Get current weather for a city")
static class GetWeather {
    @JsonPropertyDescription("City name") public String location;
    public String execute() { return "72F and sunny in " + location; }
}

// .addTool(GetWeather.class) on the params builder, then in the loop:
// GetWeather in = call.asFunction().function().arguments(GetWeather.class);
// String result = in.execute();
```

This is convenient for OpenAI itself but leans on strict-schema derivation — for maximum portability across arbitrary endpoints, prefer the raw `FunctionParameters` form above. Streaming tool calls (fragment accumulation by `index`) are covered in `streaming.md`.
