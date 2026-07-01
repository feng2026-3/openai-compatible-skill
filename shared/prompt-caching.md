# Prompt caching (OpenAI format)

Unlike the Anthropic Messages API, the OpenAI Chat Completions format has **no `cache_control` parameter**. Caching behavior is a property of the *endpoint*, not something you annotate in the request.

## OpenAI — automatic caching
OpenAI caches prompt **prefixes automatically** for eligible requests (prefix over ~1024 tokens). There is nothing to enable. You observe it on the response:
```python
usage = resp.usage
print(usage.prompt_tokens_details.cached_tokens)   # tokens served from cache
```
Cached input tokens bill at a reduced rate. To **maximize** the hit rate, structure requests so the large, stable content comes **first** and the variable content **last** — exactly the prefix-stability discipline that helps any KV cache:
- Put the frozen system prompt, tool definitions, and shared context at the start.
- Keep them **byte-identical** across requests — a changing timestamp, unsorted JSON, or a reordered tool list near the front invalidates the cached prefix.
- Put per-request variation (the user's question, request ids) at the end.
- OpenAI also supports a `prompt_cache_key` parameter to improve routing/hit-rate for requests that share a prefix — pass a stable key per prefix family.

If `cached_tokens` stays 0 across identical-prefix requests, a silent invalidator is near the front of the prompt.

## Other endpoints vary
- **DeepSeek** does automatic **context caching** and reports `prompt_cache_hit_tokens` / `prompt_cache_miss_tokens` in `usage`. Same prefix-stability advice applies.
- **Local servers** (llama.cpp, vLLM) keep a **KV/prompt cache** in-process (llama.cpp "slots", vLLM automatic prefix caching with `--enable-prefix-caching`). It's transparent and not billed; keeping the prefix stable still speeds up decoding. No request field controls it.
- **Gateways** (OpenRouter, Together, …) pass through whatever the underlying model/provider does; some surface cache stats, some don't.

## Portable rule
Design for a **stable prefix regardless of endpoint** — it helps on every backend and costs nothing where caching is absent. Do **not** add Anthropic-style `cache_control` blocks to OpenAI-format requests (they'll be rejected or ignored). Verify caching via the `usage` fields the specific endpoint reports; don't assume a number is there on unknown servers.
