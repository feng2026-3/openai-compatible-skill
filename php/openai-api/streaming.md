# Streaming — PHP (`openai-php/client`)

SSE framing, `[DONE]`, and delta accumulation are explained in `shared/streaming-concepts.md`. This file is the PHP code.

`$client->chat()->createStreamed([...])` returns an iterable of response chunks — `foreach` over it and read each `delta`.

## Basic streaming

```php
$stream = $client->chat()->createStreamed([
    'model' => $model,
    'messages' => [['role' => 'user', 'content' => 'Write a haiku about the sea.']],
    'max_tokens' => 1024,
    'stream_options' => ['include_usage' => true],   // final chunk carries usage (OpenAI + many servers)
]);

foreach ($stream as $response) {
    if (count($response->choices) === 0) {
        // Final usage chunk: choices is empty. Read usage (SDK-version dependent):
        // $response->usage?->totalTokens  — or  $response->toArray()['usage']['total_tokens'] ?? null
        continue;
    }
    $delta = $response->choices[0]->delta->content;
    if ($delta !== null) {                            // null on role/tool chunks — skip
        echo $delta;
        flush();                                      // CLI/FPM: push bytes out now, defeat output buffering
    }
}
```

Default to streaming for long outputs / high `max_tokens`. **Raise or disable the Guzzle `timeout`** on the client you inject into the factory (see README → Client Configuration) — the default request timeout can cut a long stream short.

## Accumulate the full message

```php
$parts = [];
foreach ($stream as $response) {
    $c = $response->choices[0]->delta->content ?? null;
    if ($c !== null) {
        $parts[] = $c;
    }
}
$fullText = implode('', $parts);
```

There is no higher-level "final completion" helper in this SDK — assemble the string yourself (or capture `finishReason` from the last non-empty chunk).

## Streaming tool calls

Tool-call fragments accumulate by `index`; `function->arguments` is a string built across chunks — concatenate, then `json_decode` once complete.

```php
$acc = [];   // index => ['id' => ?, 'name' => ?, 'args' => '']

$stream = $client->chat()->createStreamed([
    'model' => $model,
    'messages' => $messages,
    'tools' => $tools,
]);

foreach ($stream as $response) {
    if (count($response->choices) === 0) {
        continue;
    }
    $choice = $response->choices[0];

    foreach ($choice->delta->toolCalls ?? [] as $tc) {
        $i = $tc->index;
        $acc[$i] ??= ['id' => null, 'name' => null, 'args' => ''];
        if ($tc->id) {
            $acc[$i]['id'] = $tc->id;
        }
        if ($tc->function?->name) {
            $acc[$i]['name'] = $tc->function->name;
        }
        if ($tc->function?->arguments) {
            $acc[$i]['args'] .= $tc->function->arguments;   // string fragments — concatenate
        }
    }

    if ($choice->finishReason === 'tool_calls') {
        foreach ($acc as $slot) {
            $callArgs = json_decode($slot['args'], true);
            // execute $slot['name'] with $callArgs, then append a ['role' => 'tool', ...] message
            // (see tool-use.md for the full loop)
        }
    }
}
```

**Notes:**
- The Chat Completions stream is **not resumable** — a mid-stream disconnect means restarting the request.
- If tokens arrive all at once through a gateway (or don't appear until the end in a browser), an intermediate proxy — or PHP output buffering — is holding the SSE bytes, not your code. Call `flush()` (and `ob_end_flush()` / disable `output_buffering`) on the server side.
- `stream_options.include_usage` is ignored by some compat servers; guard for a possibly-absent usage chunk.
- The exact shape of streamed tool-call deltas can vary by SDK version — if `$tc->index` or `$tc->function` differs, inspect `$response->toArray()` for the raw chunk.
