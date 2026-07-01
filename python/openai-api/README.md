# OpenAI API — Python (`openai`)

Works against OpenAI and **any OpenAI-compatible endpoint** — set `base_url`. See `shared/endpoints.md` for per-endpoint presets and `shared/compatibility.md` for what each endpoint supports.

## Installation

```bash
pip install openai
```

## Client Initialization

```python
import os
from openai import OpenAI

# OpenAI proper — reads OPENAI_API_KEY (and OPENAI_BASE_URL if set) from env
client = OpenAI()

# Any OpenAI-compatible endpoint — the one line that makes this portable
client = OpenAI(
    base_url="http://localhost:8000/v1",   # vLLM / llama.cpp / LM Studio / Ollama / gateway
    api_key=os.environ.get("OPENAI_API_KEY", "not-needed"),  # local servers ignore it, but it must be non-empty
)

# Async
from openai import AsyncOpenAI
aclient = AsyncOpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")

# Azure is a distinct client — deployment name as model, api_version required
from openai import AzureOpenAI
az = AzureOpenAI(azure_endpoint="https://<res>.openai.azure.com",
                 api_key=os.environ["AZURE_OPENAI_API_KEY"], api_version="2024-10-21")
```

> Keep the model id in one place — `MODEL = os.environ.get("MODEL", "gpt-4o")` — so switching endpoints is a config change. Discover with `client.models.list()`.

## Client Configuration

```python
client = OpenAI(
    base_url="http://localhost:8000/v1",
    api_key="not-needed",
    timeout=60.0,        # SECONDS in Python (default 600s / 10 min)
    max_retries=3,       # default 2; retries 408/409/429/5xx + connection errors; 0 disables
    default_headers={"X-Title": "my-app"},   # some gateways need extra headers (OpenRouter, org/project)
)

# Per-request override without mutating the client
resp = client.with_options(timeout=5.0).chat.completions.create(...)
```

Set `OPENAI_LOG=debug` for SDK logging. For a proxy/custom transport, pass `http_client=httpx.Client(...)`.

## Basic Chat Request

```python
MODEL = "gpt-4o"   # or whatever the endpoint serves — discover via client.models.list()

resp = client.chat.completions.create(
    model=MODEL,
    messages=[
        {"role": "system", "content": "You are a helpful assistant."},
        {"role": "user", "content": "What is the capital of France?"},
    ],
    max_tokens=1024,
)
print(resp.choices[0].message.content)
print(resp.choices[0].finish_reason)   # "stop" | "length" | "tool_calls" | "content_filter"
print(resp.usage.prompt_tokens, resp.usage.completion_tokens, resp.usage.total_tokens)
```

The API is **stateless** — resend the full `messages` list each turn (append the assistant reply and the next user message).

## System / Developer Prompts

`{"role": "system", "content": "..."}` as the first message is portable everywhere. Newer OpenAI **reasoning** models prefer `{"role": "developer", ...}` (`system` is still accepted and mapped) — keep `system` for portability across endpoints.

## Vision (image input)

Only on vision-capable models/servers (`shared/compatibility.md`). Pass an `image_url` part — a hosted URL or an inline `data:` URL:

```python
import base64

with open("image.png", "rb") as f:
    b64 = base64.b64encode(f.read()).decode()

resp = client.chat.completions.create(
    model=MODEL,
    messages=[{
        "role": "user",
        "content": [
            {"type": "text", "text": "What's in this image?"},
            {"type": "image_url", "image_url": {"url": f"data:image/png;base64,{b64}"}},
            # or a hosted URL:
            # {"type": "image_url", "image_url": {"url": "https://example.com/x.png"}},
        ],
    }],
)
```

## Structured Outputs

Two tiers by portability (full detail: `shared/structured-outputs.md`).

**JSON mode (portable):** valid JSON, no schema guarantee — you must also tell the model to produce JSON.
```python
resp = client.chat.completions.create(
    model=MODEL,
    messages=[{"role": "user", "content": "Return {\"title\":..,\"year\":..} as JSON for the movie Alien."}],
    response_format={"type": "json_object"},
)
import json
data = json.loads(resp.choices[0].message.content)
```

**Strict schema via Pydantic (OpenAI + newer servers):** typed, schema-guaranteed.
```python
from pydantic import BaseModel

class Movie(BaseModel):
    title: str
    year: int

completion = client.beta.chat.completions.parse(   # newer SDKs also expose client.chat.completions.parse
    model=MODEL,
    messages=[{"role": "user", "content": "Extract the movie: Alien (1979)."}],
    response_format=Movie,
)
movie = completion.choices[0].message.parsed      # Movie | None
if completion.choices[0].message.refusal:         # safety refusal comes back here
    print("refused:", completion.choices[0].message.refusal)
```
`.parse()` targets OpenAI strict `json_schema` — use it only on endpoints that support it; otherwise use JSON mode + `json.loads` + validation.

## Reasoning Models

```python
resp = client.chat.completions.create(
    model="o4-mini",                    # a reasoning model the endpoint serves
    messages=[{"role": "user", "content": "Prove there are infinitely many primes."}],
    reasoning_effort="medium",          # "low" | "medium" | "high" (OpenAI); may 400 elsewhere
    max_completion_tokens=4096,         # NOT max_tokens on OpenAI reasoning models
    # do NOT pass temperature/top_p — reasoning models reject/ignore them
)
print(resp.choices[0].message.content)
print(resp.usage.completion_tokens_details.reasoning_tokens)  # hidden reasoning count (OpenAI)
# DeepSeek reasoner: resp.choices[0].message.reasoning_content  (strip before echoing history)
```
See `shared/reasoning-models.md`.

## Embeddings

A separate model; many chat-only servers omit `/v1/embeddings` (`shared/compatibility.md`).
```python
emb = client.embeddings.create(model="text-embedding-3-small", input=["hello", "world"])
vectors = [d.embedding for d in emb.data]     # list[list[float]]
print(emb.usage.prompt_tokens)
```

## Model Discovery

```python
for m in client.models.list().data:
    print(m.id)
```

## Multi-Turn Conversations

```python
messages = [{"role": "system", "content": "You are concise."}]

def send(user_text: str) -> str:
    messages.append({"role": "user", "content": user_text})
    resp = client.chat.completions.create(model=MODEL, messages=messages, max_tokens=1024)
    reply = resp.choices[0].message.content
    messages.append({"role": "assistant", "content": reply})
    return reply

send("My name is Alice.")
send("What's my name?")   # remembers because full history is resent
```

## Error Handling

```python
import openai

try:
    resp = client.chat.completions.create(model=MODEL, messages=[...])
except openai.NotFoundError:
    print("Unknown model, or this endpoint doesn't implement the route")
except openai.AuthenticationError:
    print("Bad API key")
except openai.RateLimitError as e:
    retry_after = e.response.headers.get("retry-after", "10")
    print(f"Rate limited; retry after {retry_after}s")
except openai.BadRequestError as e:
    print(f"Bad request (maybe an unsupported feature on this endpoint): {e}")
except openai.APIStatusError as e:
    print("Server error, retry later" if e.status_code >= 500 else f"API error: {e}")
except openai.APIConnectionError:
    print("Network error — check base_url and that the server is up")
```
Full class table and retry guidance: `shared/error-codes.md`.

## Async

```python
import asyncio
from openai import AsyncOpenAI

async def main():
    client = AsyncOpenAI(base_url="http://localhost:8000/v1", api_key="not-needed")
    resp = await client.chat.completions.create(
        model=MODEL, messages=[{"role": "user", "content": "Hi"}])
    print(resp.choices[0].message.content)

asyncio.run(main())
```

Streaming → `streaming.md`. Function/tool calling → `tool-use.md`.
