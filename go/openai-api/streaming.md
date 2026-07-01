# Streaming — Go

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the Go code, using `github.com/openai/openai-go/v3`.

## Basic streaming

`NewStreaming` returns a stream you drive with `stream.Next()` / `stream.Current()`, and check `stream.Err()` once the loop ends.

```go
stream := client.Chat.Completions.NewStreaming(ctx, openai.ChatCompletionNewParams{
    Model:     model,
    Messages:  []openai.ChatCompletionMessageParamUnion{openai.UserMessage("Write a haiku about the sea.")},
    MaxTokens: openai.Int(1024),
    StreamOptions: openai.ChatCompletionStreamOptionsParam{
        IncludeUsage: openai.Bool(true), // get a final usage chunk (OpenAI + many servers)
    },
})

for stream.Next() {
    chunk := stream.Current()
    if len(chunk.Choices) > 0 {
        fmt.Print(chunk.Choices[0].Delta.Content) // "" on role/tool chunks — safe to print
    } else if chunk.Usage.TotalTokens > 0 {
        fmt.Printf("\n[tokens: %d]\n", chunk.Usage.TotalTokens) // final chunk has empty Choices + usage
    }
}
if err := stream.Err(); err != nil {
    log.Fatal(err)
}
```

Default to streaming for long outputs / high `MaxTokens` to avoid client and proxy read timeouts.

## Accumulate the full message

`openai.ChatCompletionAccumulator` assembles the final `ChatCompletion` for you and reports completion events as they finish.

```go
acc := openai.ChatCompletionAccumulator{}

for stream.Next() {
    chunk := stream.Current()
    acc.AddChunk(chunk)

    if content, ok := acc.JustFinishedContent(); ok {
        _ = content // full assistant text is complete
    }
    if refusal, ok := acc.JustFinishedRefusal(); ok {
        fmt.Println("refusal:", refusal)
    }

    if len(chunk.Choices) > 0 && chunk.Choices[0].Delta.Content != "" {
        fmt.Print(chunk.Choices[0].Delta.Content)
    }
}
if err := stream.Err(); err != nil {
    log.Fatal(err)
}

full := acc.Choices[0].Message.Content // complete text
if acc.Usage.TotalTokens > 0 {
    fmt.Println("total tokens:", acc.Usage.TotalTokens)
}
```

## Streaming tool calls

Tool-call fragments accumulate by `index`; `function.arguments` is a string built across chunks. The accumulator handles this — `JustFinishedToolCall()` fires once a call is fully assembled and hands back its index, name, and complete arguments string:

```go
acc := openai.ChatCompletionAccumulator{}

stream := client.Chat.Completions.NewStreaming(ctx, openai.ChatCompletionNewParams{
    Model:    model,
    Messages: messages,
    Tools:    tools,
})

for stream.Next() {
    acc.AddChunk(stream.Current())

    if tool, ok := acc.JustFinishedToolCall(); ok {
        // tool.Index, tool.Name, tool.Arguments (a complete JSON string)
        var args map[string]any
        json.Unmarshal([]byte(tool.Arguments), &args)
        // execute tool.Name with args, then append an openai.ToolMessage(result, <id>) — see tool-use.md
    }
}
if err := stream.Err(); err != nil {
    log.Fatal(err)
}
```

To do it by hand instead of with the accumulator, read `chunk.Choices[0].Delta.ToolCalls`, key a buffer by `tc.Index`, and concatenate `tc.Function.Arguments` fragments until `chunk.Choices[0].FinishReason == "tool_calls"`, then `json.Unmarshal` the joined string once.

**Notes:** the Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request. Always call `stream.Err()` after the loop; a network error surfaces there, not as a panic. If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code. `IncludeUsage` is ignored by some compatible servers.
