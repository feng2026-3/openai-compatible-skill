# Streaming — C# / .NET

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the C# code, using the official `OpenAI` SDK (`OpenAI.Chat`).

## Basic streaming

`CompleteChatStreaming` returns a `CollectionResult<StreamingChatCompletionUpdate>` you iterate with `foreach`. Each update's `ContentUpdate` is a `ChatMessageContent` (a list of parts) that is empty on role/tool/usage-only chunks — guard before indexing.

```csharp
using OpenAI.Chat;

ChatCompletionOptions options = new() { MaxOutputTokenCount = 1024 };
List<ChatMessage> messages = [ new UserChatMessage("Write a haiku about the sea.") ];

foreach (StreamingChatCompletionUpdate update in client.CompleteChatStreaming(messages, options))
{
    if (update.ContentUpdate.Count > 0)
        Console.Write(update.ContentUpdate[0].Text);
}
```

Default to streaming for long outputs / high `MaxOutputTokenCount` to avoid client and proxy read timeouts.

## Accumulate the full message + usage

The SDK requests usage for you, so the **final** update carries `Usage` (empty `ContentUpdate`). Guard for null — some compat servers omit it.

```csharp
using System.Text;
using OpenAI.Chat;

StringBuilder sb = new();
ChatFinishReason? finish = null;

await foreach (StreamingChatCompletionUpdate update in client.CompleteChatStreamingAsync(messages, options))
{
    foreach (ChatMessageContentPart part in update.ContentUpdate)
        sb.Append(part.Text);

    if (update.FinishReason is { } reason)
        finish = reason;                       // Stop | Length | ToolCalls | ContentFilter

    if (update.Usage is { } usage)             // final chunk only
        Console.WriteLine($"\n[tokens: {usage.TotalTokenCount}]");
}

string fullText = sb.ToString();
```

`CompleteChatStreamingAsync` returns an `AsyncCollectionResult<StreamingChatCompletionUpdate>` — iterate with `await foreach`.

## Streaming tool calls

Tool-call fragments arrive as `StreamingChatToolCallUpdate` items, accumulated by **`Index`**. The `Id`/`FunctionName` land in early fragments; `FunctionArgumentsUpdate` is a `BinaryData` chunk of the JSON arguments string — concatenate the chunks, then parse once `FinishReason == ToolCalls`.

```csharp
using System.Text;
using System.Text.Json;
using OpenAI.Chat;

var acc = new Dictionary<int, ToolCallBuilder>();

await foreach (StreamingChatCompletionUpdate update in client.CompleteChatStreamingAsync(messages, options))
{
    foreach (StreamingChatToolCallUpdate tcu in update.ToolCallUpdates)
    {
        if (!acc.TryGetValue(tcu.Index, out ToolCallBuilder? slot))
            acc[tcu.Index] = slot = new ToolCallBuilder();

        if (tcu.ToolCallId is not null) slot.Id = tcu.ToolCallId;
        if (tcu.FunctionName is not null) slot.Name = tcu.FunctionName;
        if (tcu.FunctionArgumentsUpdate is { } chunk)
            slot.Args.Append(chunk.ToString());   // BinaryData.ToString() -> the JSON fragment
    }

    if (update.FinishReason == ChatFinishReason.ToolCalls)
    {
        foreach (ToolCallBuilder slot in acc.Values)
        {
            using JsonDocument args = JsonDocument.Parse(slot.Args.ToString());
            // execute slot.Name with args, then append a ToolChatMessage(slot.Id!, result)
        }
    }
}

// Top-level statements require helper types at the END of the file:
sealed class ToolCallBuilder
{
    public string? Id;
    public string? Name;
    public StringBuilder Args = new();
}
```

## Notes

- The Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request.
- If tokens arrive all at once through a gateway, an intermediate proxy is buffering SSE, not your code.
- Streamed `Usage` is populated on the final update on OpenAI and many compat servers, but **silently absent on some** — never assume it.
- `ContentUpdate` being a list (not a single string) mirrors the wire delta: iterate its parts, don't assume `[0]` exists.
