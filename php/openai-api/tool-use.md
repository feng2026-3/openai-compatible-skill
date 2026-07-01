# Function / Tool Calling — PHP (`openai-php/client`)

Concepts and the loop shape are in `shared/tool-use-concepts.md`. This file is the PHP code.

## Define tools

```php
$tools = [[
    'type' => 'function',
    'function' => [
        'name' => 'get_weather',
        'description' => 'Get current weather for a city',
        'parameters' => [
            'type' => 'object',
            'properties' => [
                'location' => ['type' => 'string', 'description' => 'City name'],
            ],
            'required' => ['location'],
            'additionalProperties' => false,
        ],
        // 'strict' => true,   // OpenAI: constrain arguments to the schema exactly (no-op / may 400 elsewhere)
    ],
]];
```

## The tool loop (manual — portable)

```php
<?php

function get_weather(string $location): string {
    return "72F and sunny in {$location}";
}

$toolsImpl = [
    'get_weather' => fn (array $args) => get_weather($args['location']),
];

$messages = [['role' => 'user', 'content' => "What's the weather in Paris?"]];

while (true) {
    $response = $client->chat()->create([
        'model' => $model,
        'messages' => $messages,
        'tools' => $tools,
        'max_tokens' => 1024,
        // 'parallel_tool_calls' => false,  // OpenAI: force one call at a time (not universal)
    ]);
    $message = $response->choices[0]->message;

    if ($response->choices[0]->finishReason !== 'tool_calls') {
        echo $message->content;          // normal answer — done
        break;
    }

    // Append the assistant message verbatim (carries tool_calls in snake_case).
    // ->toArray() mirrors Python's msg.model_dump(); strip null keys if a picky server rejects them.
    $messages[] = $message->toArray();

    // One tool result per tool_call_id — all appended before the next request
    foreach ($message->toolCalls as $call) {
        $args = json_decode($call->function->arguments, true);   // arguments is a JSON STRING
        try {
            $result = $toolsImpl[$call->function->name]($args);
        } catch (\Throwable $e) {
            $result = "error: {$e->getMessage()}";               // still return a result; don't drop it
        }
        $messages[] = [
            'role' => 'tool',
            'tool_call_id' => $call->id,
            'content' => (string) $result,
        ];
    }
}
```

Key points (see `shared/tool-use-concepts.md`):
- `$call->function->arguments` is a **JSON string** — always `json_decode(...)` it. Empty-arg calls send `"{}"`.
- Every `tool_call_id` needs exactly one matching `['role' => 'tool', ...]` message or the next call 400s.
- Parallel calls come as multiple entries in `$message->toolCalls` — loop over all of them.
- Read the tool-call fields as `$call->id`, `$call->function->name`, `$call->function->arguments`.

## Forcing / restricting tool choice

```php
'tool_choice' => 'auto'      // default when tools present
'tool_choice' => 'none'      // don't call a tool this turn
'tool_choice' => 'required'  // must call some tool (OpenAI; not universal)
'tool_choice' => ['type' => 'function', 'function' => ['name' => 'get_weather']]  // force one (OpenAI)
```

On endpoints that ignore `'required'` / named forcing, prompt-instruct and check whether `$message->toolCalls` is non-empty.

## Structured output via a forced tool (fallback)

When a server supports tool calling but not `response_format`, define one tool whose `parameters` is your schema, force it, and read the arguments:

```php
$response = $client->chat()->create([
    'model' => $model,
    'messages' => $messages,
    'tools' => [$extractTool],
    'tool_choice' => ['type' => 'function', 'function' => ['name' => 'extract']],
]);
$data = json_decode($response->choices[0]->message->toolCalls[0]->function->arguments, true);
```

Streaming tool calls (fragment accumulation by `index`) are covered in `streaming.md`.
