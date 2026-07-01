# Reasoning models

Reasoning models "think" before answering. This covers OpenAI's reasoning tiers (o-series, gpt-5 reasoning) and compatible reasoning models served elsewhere (DeepSeek-R1 / `deepseek-reasoner`, QwQ, and models served via vLLM/TGI with reasoning parsers).

## `reasoning_effort`
Top-level parameter controlling how much the model thinks:
```json
{"model": "<reasoning-model>", "reasoning_effort": "medium",
 "messages": [{"role": "user", "content": "..."}]}
```
Values `"low" | "medium" | "high"` (OpenAI added `"minimal"` on some tiers). Higher = more reasoning tokens, higher latency and cost. **Not all compatible servers accept it** — omit or feature-detect on unknown endpoints (a server that doesn't know it may 400).

## Token budget: `max_completion_tokens`, not `max_tokens`
OpenAI reasoning models **deprecate `max_tokens`** in favor of `max_completion_tokens`, and the hidden reasoning tokens count against it. Set it generously — too low and the model spends the whole budget thinking and returns empty visible content (`finish_reason: "length"` with no text). Most *non-OpenAI* compatible servers still accept `max_tokens`; use `max_completion_tokens` for OpenAI reasoning tiers, `max_tokens` for portable/local code.

## Sampling params are usually off-limits
OpenAI reasoning models reject or ignore `temperature`, `top_p`, `presence_penalty`, etc. — leave them unset. Some compatible reasoning models (DeepSeek) *do* accept `temperature`. Don't send sampling params to an OpenAI reasoning model.

## Where the reasoning text goes
- **OpenAI:** the chain of thought is **not returned.** You get only a count: `usage.completion_tokens_details.reasoning_tokens`. Budget and price for it, but you can't read it.
- **DeepSeek `deepseek-reasoner`:** returns the reasoning as `choices[0].message.reasoning_content` (separate from `content`). When streaming, it arrives as `delta.reasoning_content`. **Do not** send `reasoning_content` back in the next request's history — strip it; only echo `content`.
- **Open models via vLLM/SGLang/TGI** with a reasoning parser: may expose `reasoning_content` similarly, or emit `<think>…</think>` inline in `content` (you split it out yourself). Behavior depends on server flags (e.g. vLLM `--reasoning-parser`).

## Roles: `developer` vs `system`
Newer OpenAI reasoning models treat the first instruction message as the **`developer`** role; `system` is still accepted and mapped to it. For portability keep using `system` — non-OpenAI servers may not recognize `developer`.

## Practical guidance
- Default to a **non**-reasoning model for simple/latency-sensitive work; reach for reasoning on genuinely hard multi-step problems.
- Set `max_completion_tokens` high (thousands) so reasoning doesn't starve the answer.
- Prompt them **less** — reasoning models do worse with heavy step-by-step scaffolding; state the task and desired output, let them think.
- Feature-detect on unknown endpoints: try `reasoning_effort`, catch a 400, retry without it.
