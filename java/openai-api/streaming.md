# Streaming — Java

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the Java code.

Streaming uses `client.chat().completions().createStreaming(params)`, which returns a `StreamResponse<ChatCompletionChunk>`. **Always close it** — use try-with-resources so the connection is released even if you stop early.

## Basic streaming

```java
import com.openai.core.http.StreamResponse;
import com.openai.models.chat.completions.ChatCompletionChunk;
import com.openai.models.chat.completions.ChatCompletionCreateParams;
import com.openai.models.chat.completions.ChatCompletionStreamOptions;

ChatCompletionCreateParams params = ChatCompletionCreateParams.builder()
    .model(MODEL)
    .addUserMessage("Write a haiku about the sea.")
    .maxCompletionTokens(1024)
    .streamOptions(ChatCompletionStreamOptions.builder()
        .includeUsage(true)      // emit a final usage chunk (OpenAI + many servers; ignored by some)
        .build())
    .build();

try (StreamResponse<ChatCompletionChunk> stream = client.chat().completions().createStreaming(params)) {
    stream.stream().forEach(chunk -> {
        chunk.choices().forEach(choice ->
            choice.delta().content().ifPresent(System.out::print));   // Optional — absent on role/tool chunks
        chunk.usage().ifPresent(u ->                                   // final chunk: empty choices + usage
            System.out.println("\n[tokens: " + u.totalTokens() + "]"));
    });
}
```

Default to streaming for long outputs / high `maxCompletionTokens` to avoid client and proxy read timeouts.

## Accumulate the full message

The delta-content stream chains cleanly with `flatMap` — `content()` is an `Optional<String>`, so `.stream()` yields zero or one element:

```java
StringBuilder full = new StringBuilder();
try (StreamResponse<ChatCompletionChunk> stream = client.chat().completions().createStreaming(params)) {
    stream.stream()
        .flatMap(chunk -> chunk.choices().stream())
        .flatMap(choice -> choice.delta().content().stream())
        .forEach(full::append);
}
```

Or let the SDK helper assemble the final `ChatCompletion` for you — accumulate each chunk, then read the finished object:

```java
import com.openai.helpers.ChatCompletionAccumulator;

ChatCompletionAccumulator accumulator = ChatCompletionAccumulator.create();

try (StreamResponse<ChatCompletionChunk> stream = client.chat().completions().createStreaming(params)) {
    stream.stream()
        .peek(accumulator::accumulate)   // feed every chunk to the accumulator
        .flatMap(chunk -> chunk.choices().stream())
        .flatMap(choice -> choice.delta().content().stream())
        .forEach(System.out::print);
}

ChatCompletion finalCompletion = accumulator.chatCompletion();   // full object: message, finishReason, usage
finalCompletion.choices().get(0).message().content().ifPresent(System.out::println);
```

(With a `StructuredChatCompletionCreateParams<T>`, use `accumulator.chatCompletion(T.class)` to get typed content back.)

## Streaming tool calls

Tool-call fragments arrive spread across chunks and are keyed by `index`; `function().arguments()` is a partial string built up across chunks — concatenate per index, then parse once complete.

```java
import com.fasterxml.jackson.databind.JsonNode;
import com.fasterxml.jackson.databind.ObjectMapper;
import java.util.HashMap;
import java.util.Map;

class Slot { String id; String name; StringBuilder args = new StringBuilder(); }
Map<Long, Slot> acc = new HashMap<>();
ObjectMapper JSON = new ObjectMapper();

try (StreamResponse<ChatCompletionChunk> stream = client.chat().completions().createStreaming(params)) {
    stream.stream().forEach(chunk -> {
        for (var choice : chunk.choices()) {
            choice.delta().toolCalls().ifPresent(calls -> {
                for (var tc : calls) {
                    Slot slot = acc.computeIfAbsent(tc.index(), k -> new Slot());
                    tc.id().ifPresent(id -> slot.id = id);
                    tc.function().ifPresent(fn -> {
                        fn.name().ifPresent(n -> slot.name = n);
                        fn.arguments().ifPresent(a -> slot.args.append(a));   // fragment
                    });
                }
            });
            // choice.finishReason() is Optional<FinishReason>; TOOL_CALLS means the args are complete
            choice.finishReason().ifPresent(reason -> {
                for (Slot slot : acc.values()) {
                    try {
                        JsonNode callArgs = JSON.readTree(slot.args.toString());
                        // execute slot.name with callArgs, then append a tool-result message (see tool-use.md)
                    } catch (Exception ignored) {}
                }
            });
        }
    });
}
```

## Async streaming

The async client streams via `.subscribe(...)`; drive it to completion with the returned future:

```java
OpenAIClientAsync async = OpenAIOkHttpClientAsync.fromEnv();

async.chat().completions().createStreaming(params)
    .subscribe(chunk -> chunk.choices().stream()
        .flatMap(choice -> choice.delta().content().stream())
        .forEach(System.out::print))
    .onCompleteFuture()
    .join();
```

**Notes:** the Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request. If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code. `includeUsage` is ignored by some compat servers. Tool definitions and the result round-trip are in `tool-use.md`.
