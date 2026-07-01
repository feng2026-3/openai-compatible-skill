# Function / Tool Calling — Go

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the Go code, using `github.com/openai/openai-go/v3`.

## Define tools

Tools go in a `[]openai.ChatCompletionToolUnionParam`. Build each with the `openai.ChatCompletionFunctionTool(...)` helper; the JSON schema is a plain `openai.FunctionParameters` map.

```go
tools := []openai.ChatCompletionToolUnionParam{
    openai.ChatCompletionFunctionTool(openai.FunctionDefinitionParam{
        Name:        "get_weather",
        Description: openai.String("Get current weather for a city"),
        Parameters: openai.FunctionParameters{
            "type": "object",
            "properties": map[string]any{
                "location": map[string]any{"type": "string", "description": "City name"},
            },
            "required":             []string{"location"},
            "additionalProperties": false,
        },
        // Strict: openai.Bool(true), // OpenAI: constrain arguments to the schema exactly (no-op elsewhere)
    }),
}
```

## The tool loop (manual — portable)

```go
func getWeather(location string) string { return "72F and sunny in " + location }

messages := []openai.ChatCompletionMessageParamUnion{
    openai.UserMessage("What's the weather in Paris?"),
}

for {
    resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
        Model:     model,
        Messages:  messages,
        Tools:     tools,
        MaxTokens: openai.Int(1024),
        // ParallelToolCalls: openai.Bool(false), // OpenAI: force one call at a time
    })
    if err != nil {
        log.Fatal(err)
    }
    msg := resp.Choices[0].Message

    if len(msg.ToolCalls) == 0 { // no tool calls — normal answer, done
        fmt.Println(msg.Content)
        break
    }

    // Append the assistant message verbatim (it carries the tool_calls) via ToParam()
    messages = append(messages, msg.ToParam())

    // One tool result per tool_call id — all appended before the next request
    for _, call := range msg.ToolCalls {
        var args struct {
            Location string `json:"location"`
        }
        if err := json.Unmarshal([]byte(call.Function.Arguments), &args); err != nil { // arguments is a JSON STRING
            messages = append(messages, openai.ToolMessage("error: bad arguments", call.ID))
            continue
        }

        var result string
        switch call.Function.Name {
        case "get_weather":
            result = getWeather(args.Location)
        default:
            result = "error: unknown tool " + call.Function.Name // still return a result; don't drop it
        }
        messages = append(messages, openai.ToolMessage(result, call.ID))
    }
}
```

Key points (see `shared/tool-use-concepts.md`):
- `call.Function.Arguments` is a **JSON string** — always `json.Unmarshal` it into a struct or `map[string]any`.
- Every tool-call `call.ID` needs exactly one matching `openai.ToolMessage(result, call.ID)` or the next call 400s.
- Parallel calls arrive as multiple entries in `msg.ToolCalls` — loop over all of them.
- `openai.ToolMessage(content, toolCallID)` takes the result string first, the id second.

## Forcing / restricting tool choice

Set `ToolChoice` (an `openai.ChatCompletionToolChoiceOptionUnionParam`). String modes go in `OfAuto`; forcing a specific function uses `OfFunctionToolChoice`.

```go
// Default is "auto" when tools are present.
ToolChoice: openai.ChatCompletionToolChoiceOptionUnionParam{OfAuto: openai.String("none")},     // don't call a tool this turn
ToolChoice: openai.ChatCompletionToolChoiceOptionUnionParam{OfAuto: openai.String("required")}, // must call some tool (OpenAI; not universal)

// Force one specific function (OpenAI):
ToolChoice: openai.ChatCompletionToolChoiceOptionUnionParam{
    OfFunctionToolChoice: &openai.ChatCompletionNamedToolChoiceParam{
        Function: openai.ChatCompletionNamedToolChoiceFunctionParam{Name: "get_weather"},
    },
},
```

> The union field names (`OfAuto`, `OfFunctionToolChoice`) are SDK-version-specific. If they don't compile, confirm with `go doc github.com/openai/openai-go/v3.ChatCompletionToolChoiceOptionUnionParam`.

On endpoints that ignore `"required"` / named forcing, prompt-instruct instead and check whether `msg.ToolCalls` is populated.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `response_format`, define one tool whose `Parameters` is your schema, force it, and read the arguments:

```go
resp, err := client.Chat.Completions.New(ctx, openai.ChatCompletionNewParams{
    Model:    model,
    Messages: messages,
    Tools:    []openai.ChatCompletionToolUnionParam{extractTool},
    ToolChoice: openai.ChatCompletionToolChoiceOptionUnionParam{
        OfFunctionToolChoice: &openai.ChatCompletionNamedToolChoiceParam{
            Function: openai.ChatCompletionNamedToolChoiceFunctionParam{Name: "extract"},
        },
    },
})
var data MySchema
json.Unmarshal([]byte(resp.Choices[0].Message.ToolCalls[0].Function.Arguments), &data)
```

## Typed helpers

Prefer the SDK constructors (`openai.ChatCompletionFunctionTool`, `openai.UserMessage`, `openai.ToolMessage`, `openai.AssistantMessage`) over hand-rolled param structs — they set the discriminator fields for you. Streaming tool calls (fragment accumulation by `index`) are covered in `streaming.md`.
