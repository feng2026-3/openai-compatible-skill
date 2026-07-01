# Error handling

## HTTP status codes (OpenAI format)
| Status | Meaning | Retry? |
|---|---|---|
| 400 | `invalid_request_error` — bad params, malformed schema, unsupported feature on this endpoint | No — fix the request |
| 401 | Bad/missing API key | No |
| 403 | Not permitted (region, model access) | No |
| 404 | Unknown model or route (e.g. endpoint doesn't implement `/v1/responses`) | No |
| 409 | Conflict | Sometimes |
| 422 | Unprocessable (some compat servers use this for schema/validation errors) | No |
| 429 | Rate limit **or** out of quota — check the body/`type` | Yes, with backoff (honor `retry-after`) |
| 500 / 502 / 503 / 504 | Server/upstream error | Yes, with backoff |

The SDKs auto-retry `408/409/429/5xx` + connection errors (default 2). Only add custom retry logic for behavior beyond that.

**Non-OpenAI endpoints may not return the standard error envelope** (`{"error": {"message","type","code","param"}}`). A local server might send a bare string, a different JSON shape, or an HTML 502 from a proxy. Guard before reading `.code`/`.type`/`.param`; fall back to the HTTP status and raw body.

## Typed exception classes per SDK

| Language | Base class | Notable subclasses |
|---|---|---|
| Python | `openai.OpenAIError` → `openai.APIError` | `APIStatusError`, `APIConnectionError`, `APITimeoutError`, `BadRequestError` (400), `AuthenticationError` (401), `PermissionDeniedError` (403), `NotFoundError` (404), `UnprocessableEntityError` (422), `RateLimitError` (429), `InternalServerError` (5xx) |
| TypeScript | `OpenAI.APIError` | `APIConnectionError`, `APIConnectionTimeoutError`, `BadRequestError`, `AuthenticationError`, `PermissionDeniedError`, `NotFoundError`, `UnprocessableEntityError`, `RateLimitError`, `InternalServerError` |
| Go | error implements `*openai.Error` | inspect `.StatusCode`; use `errors.As(err, &apierr)` |
| Java | `com.openai.errors.OpenAIException` | `BadRequestException`, `UnauthorizedException`, `PermissionDeniedException`, `NotFoundException`, `RateLimitException`, `UnprocessableEntityException`, `InternalServerException`, `OpenAIServiceException` |
| Ruby | `OpenAI::Errors::Error` | `APIStatusError`, `BadRequestError`, `AuthenticationError`, `RateLimitError`, … |
| C# / .NET | `ClientResultException` (from `System.ClientModel`) | read `.Status`; message carries the body |
| PHP | `OpenAI\Exceptions\ErrorException` / `TransporterException` | `ErrorException` carries `getErrorMessage()`, `getErrorCode()`, `getErrorType()` |

## Pattern: catch specific first
Chain most-specific → least-specific so retryable (429/5xx/network) and non-retryable (400/401/404) failures are handled distinctly. Example (Python):

```python
import openai
try:
    resp = client.chat.completions.create(...)
except openai.NotFoundError:
    ...   # wrong model / route not implemented on this endpoint
except openai.RateLimitError as e:
    retry_after = int(e.response.headers.get("retry-after", "10"))
    ...
except openai.APIStatusError as e:
    if e.status_code >= 500: ...   # retry
    else: ...                      # other 4xx — fix request
except openai.APIConnectionError:
    ...   # network / wrong base_url / server down
```

Go uses `errors.As(err, &apierr)` then `switch apierr.StatusCode`. Java catches the specific `*Exception` subclasses, falling through to `OpenAIServiceException`.

## Endpoint-specific gotchas
- **Wrong `base_url`** surfaces as a connection error or a 404 on `/chat/completions` — verify the URL ends in `/v1` and the server is up.
- **Missing/empty API key** on the SDK side raises *before* the request (client-construction error), not as a 401.
- **Unsupported feature** (e.g. `json_schema`, `tool_choice:"required"`) usually returns 400/422 — catch it and degrade (`compatibility.md`).
