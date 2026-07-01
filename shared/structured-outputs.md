# Structured outputs

Two mechanisms, in decreasing portability. Pick based on the endpoint (`compatibility.md`).

## 1. JSON mode — `{"type": "json_object"}` (widely supported)
```json
"response_format": {"type": "json_object"}
```
Guarantees the output is **syntactically valid JSON** — not any particular schema. **You must also instruct the model to produce JSON** in the prompt (describe the fields you want), or OpenAI returns a 400. Validate the parsed object yourself. This is the safe default on unknown/local endpoints.

## 2. Strict JSON Schema — `{"type": "json_schema", strict: true}` (OpenAI + newer servers)
```json
"response_format": {
  "type": "json_schema",
  "json_schema": {
    "name": "extraction",
    "strict": true,
    "schema": {
      "type": "object",
      "properties": {
        "title": {"type": "string"},
        "year":  {"type": "integer"}
      },
      "required": ["title", "year"],
      "additionalProperties": false
    }
  }
}
```
Guarantees the reply **conforms to the schema**. Requirements (OpenAI strict mode):
- `"additionalProperties": false` on every object.
- **Every** property listed in `required` (optional fields are modeled as a union with `null`, e.g. `{"type": ["string","null"]}`).
- Supported subset of JSON Schema — no `patternProperties`, limited `format`, bounded nesting/enum sizes; unsupported keywords error.
- Root must be an object (wrap arrays as `{"items": [...]}`).

**Portability:** available on OpenAI and recent **vLLM** (guided decoding), **TGI**, and a few gateways. **Many local/older servers don't implement it** — attempting it returns 400/422. Degrade to JSON mode + prompt + client-side validation.

## SDK parse helpers (Python / TypeScript)
The Python and TS SDKs turn a Pydantic/Zod type into the schema *and* parse the result back into a typed object:

```python
# Python
from pydantic import BaseModel
class Extraction(BaseModel):
    title: str
    year: int

completion = client.beta.chat.completions.parse(
    model=MODEL,
    messages=[{"role": "user", "content": "..."}],
    response_format=Extraction,
)
obj = completion.choices[0].message.parsed   # Extraction | None
```
```ts
// TypeScript
import { zodResponseFormat } from "openai/helpers/zod";
import { z } from "zod";
const Extraction = z.object({ title: z.string(), year: z.number().int() });
const completion = await client.beta.chat.completions.parse({
  model: MODEL,
  messages: [{ role: "user", content: "..." }],
  response_format: zodResponseFormat(Extraction, "extraction"),
});
const obj = completion.choices[0].message.parsed;
```
These helpers target OpenAI strict schema — point them only at endpoints that support it.

## Refusals (OpenAI)
With structured outputs, a safety refusal comes back as `message.refusal` (a string) instead of `message.parsed`/`content`. Check it before using the parsed value.

## Structured output via tools (alternative)
You can also force structured data by defining a single tool with your schema as `parameters` and `tool_choice` forcing it — then read `tool_calls[0].function.arguments`. Useful when a server supports tool calling but not `response_format`. Still validate.
