# Models — discover, don't hardcode

There is **no fixed model list in this skill.** The model set is defined by whatever your `base_url` serves, and OpenAI's own lineup changes faster than any cached table. The correct workflow is always: **discover, then use the exact id.**

## Discover what an endpoint serves

```python
for m in client.models.list().data:
    print(m.id, getattr(m, "owned_by", ""))
```

```bash
curl -s $BASE_URL/models -H "Authorization: Bearer $API_KEY" | jq '.data[].id'
```

`GET /v1/models` returns `{"object":"list","data":[{"id":..., "object":"model", "created":..., "owned_by":...}]}`. **There is no standard `context_window`, price, or capability field** — most servers return only `id` (and sometimes `owned_by`/`created`). For context length, pricing, and capabilities you must consult the provider's docs (`live-sources.md`), not the models endpoint.

## Model ids are endpoint-specific
- **OpenAI:** short ids (e.g. `gpt-4o`, `o4-mini`, `gpt-5.x` — *verify against `/v1/models`; don't trust a remembered string*). Some ids are dated snapshots; the undated alias points at the current snapshot.
- **Azure:** you pass a **deployment name**, not a model id.
- **Together / Fireworks / OpenRouter:** namespaced ids (`meta-llama/Llama-3.3-70B-Instruct-Turbo`, `accounts/fireworks/models/...`, `anthropic/claude-...` via OpenRouter).
- **Ollama:** `name:tag` (`llama3.1:8b`). **vLLM/TGI/llama.cpp:** the HF repo id or the name you loaded the weights under.
- **DeepSeek:** `deepseek-chat`, `deepseek-reasoner`.

Keep the id in **one variable/const** so pointing at another endpoint is a single edit:

```python
MODEL = os.environ.get("MODEL", "gpt-4o")   # override per endpoint
```

## Picking a model
- Use what the user names. If they don't name one, **list models and pick from what's actually served** — don't invent an id.
- On OpenAI, default to the latest general model the user is entitled to; confirm via `/v1/models`.
- For reasoning-heavy tasks, prefer a reasoning model if the endpoint has one (`shared/reasoning-models.md`).
- Embeddings use a **separate** model (e.g. `text-embedding-3-small` on OpenAI); it won't appear as a chat option and may live on a different endpoint entirely.

## "Which model / how much does it cost?"
**Never answer from memory.** Pricing and context windows drift and are provider-specific. Either:
1. Query `/v1/models` for availability, and
2. WebFetch the provider's pricing/models page from `shared/live-sources.md`.

State clearly that pricing depends on the endpoint (OpenAI, a gateway markup, or free/local).
