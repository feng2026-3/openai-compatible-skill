# Function / Tool Calling — C# / .NET

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the C# code, using the official `OpenAI` SDK (`OpenAI.Chat`).

## Define tools

`ChatTool.CreateFunctionTool` takes the JSON Schema as `BinaryData` (build it from a raw JSON string, or serialize an object with `BinaryData.FromObjectAsJson`). `functionSchemaIsStrict: true` opts into OpenAI strict mode (a no-op elsewhere — still validate arguments yourself).

```csharp
using System;
using OpenAI.Chat;

ChatTool getWeatherTool = ChatTool.CreateFunctionTool(
    functionName: "get_weather",
    functionDescription: "Get current weather for a city",
    functionParameters: BinaryData.FromString("""
    {
      "type": "object",
      "properties": { "location": { "type": "string", "description": "City name" } },
      "required": ["location"],
      "additionalProperties": false
    }
    """),
    functionSchemaIsStrict: false);   // true = constrain arguments to the schema exactly (OpenAI)
```

Attach tools via `ChatCompletionOptions.Tools` (an `IList<ChatTool>` — use a collection initializer):

```csharp
ChatCompletionOptions options = new()
{
    Tools = { getWeatherTool },
    // AllowParallelToolCalls = false,   // OpenAI: force one call at a time
};
```

## The tool loop (manual — portable)

```csharp
using System.Text.Json;
using OpenAI.Chat;

static string GetWeather(string location) => $"72F and sunny in {location}";

List<ChatMessage> messages = [ new UserChatMessage("What's the weather in Paris?") ];

bool requiresAction;
do
{
    requiresAction = false;
    ChatCompletion completion = client.CompleteChat(messages, options);

    switch (completion.FinishReason)
    {
        case ChatFinishReason.Stop:
            messages.Add(new AssistantChatMessage(completion));   // final answer
            Console.WriteLine(completion.Content[0].Text);
            break;

        case ChatFinishReason.ToolCalls:
            // Echo the assistant turn verbatim — it carries the tool_calls.
            messages.Add(new AssistantChatMessage(completion));

            // One tool result per ToolCall.Id — all appended before the next request.
            foreach (ChatToolCall toolCall in completion.ToolCalls)
            {
                string result;
                try
                {
                    // FunctionArguments is BinaryData holding a JSON STRING — parse it.
                    using JsonDocument args = JsonDocument.Parse(toolCall.FunctionArguments);
                    result = toolCall.FunctionName switch
                    {
                        "get_weather" => GetWeather(args.RootElement.GetProperty("location").GetString()!),
                        _ => throw new NotSupportedException(toolCall.FunctionName),
                    };
                }
                catch (Exception e)
                {
                    result = $"error: {e.Message}";   // still return a result; don't drop it
                }
                messages.Add(new ToolChatMessage(toolCall.Id, result));
            }
            requiresAction = true;   // loop again with the tool results appended
            break;

        case ChatFinishReason.Length:
            throw new InvalidOperationException("Truncated — raise MaxOutputTokenCount.");

        default:
            break;
    }
} while (requiresAction);
```

Key points (see `shared/tool-use-concepts.md`):
- `toolCall.FunctionArguments` is **`BinaryData` wrapping a JSON string** — `JsonDocument.Parse` it; never substring the raw text.
- Every `ToolCall.Id` needs exactly one matching `ToolChatMessage(id, result)` before the next call, or it 400s.
- Parallel calls arrive as multiple entries in `completion.ToolCalls` — loop over all of them. Many local servers emit only one per turn; code defensively anyway.
- `new AssistantChatMessage(completion)` reconstructs the assistant turn (with its tool calls) for you — no manual block rebuild.

## Forcing / restricting tool choice

Set `ChatCompletionOptions.ToolChoice` with a `ChatToolChoice` factory:

```csharp
options.ToolChoice = ChatToolChoice.CreateAutoChoice();              // default when tools present
options.ToolChoice = ChatToolChoice.CreateNoneChoice();             // don't call a tool this turn
options.ToolChoice = ChatToolChoice.CreateRequiredChoice();         // must call some tool (OpenAI; not universal)
options.ToolChoice = ChatToolChoice.CreateFunctionChoice("get_weather");  // force one (OpenAI; not universal)
```

On endpoints that ignore `Required`/named forcing, prompt-instruct and check whether `completion.ToolCalls` came back non-empty.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `ResponseFormat`, define one tool whose parameters are your schema, force it, and read the arguments:

```csharp
ChatCompletionOptions options = new()
{
    Tools = { extractTool },
    ToolChoice = ChatToolChoice.CreateFunctionChoice("extract"),
};
ChatCompletion completion = client.CompleteChat(messages, options);
using JsonDocument data = JsonDocument.Parse(completion.ToolCalls[0].FunctionArguments);
```

Still validate the parsed object — `strict` is a no-op on endpoints that don't implement it.

## Notes

- The legacy `Functions`/`FunctionChoice` members on `ChatCompletionOptions` are `[Obsolete]` — use `Tools`/`ToolChoice`.
- Streaming tool calls arrive as fragments accumulated by `Index` (`StreamingChatToolCallUpdate`) — see `streaming.md`.
- Prefer building schemas from a raw JSON string (or `BinaryData.FromObjectAsJson(new { ... })`) rather than hand-serializing — keep the schema readable and validate arguments after parsing regardless of `strict`.
