# API contract (draft)

This is a project-owned API inspired by common chat-completion conventions, not a promise of exact OpenAI compatibility. Only /healthz belongs to task 001; other paths are proposals for review.

## Health

GET /healthz
- 200 application/json: {"status":"ok"}
- Unauthenticated local liveness; do not reveal config or dependency details.
- No readiness endpoint until dependencies/policy bootstrap need one.

## Chat completion proposal

POST /v1/chat/completions

Headers:
- Authorization: Bearer <gateway-app-key>
- X-Provider-Api-Key: <synthetic-or-real-provider-key> (for BYOK providers only; never logged)
- Content-Type: application/json

```json
{
  "provider": "mock",
  "model": "mock-echo",
  "messages": [{"role": "user", "content": "Summarize this fictional note."}],
  "stream": false
}
```

S1 accepts a small text-only subset. Reject unknown provider/model or unsupported parameters; no client-controlled upstream URL. Tenant/app identity comes from gateway auth. Mock does not require provider credentials. Provider key shape depends on actual provider adapter; AWS signing is a later design, not equivalent to an API key in all cases.

Illustrative response:

```json
{
  "id": "req_demo",
  "model": "mock-echo",
  "content": "Fictional response",
  "usage": {"input_tokens": 0, "output_tokens": 0}
}
```

Usage may be absent if unavailable; do not fabricate counts. The zero values above are illustrative only. Define supported roles, parameter validation and body limits in the handler feature.

| Status | Meaning |
|---|---|
| 400 | Invalid schema, unknown or unsupported parameter |
| 401 | Missing/invalid gateway credential |
| 403 | Policy block or forbidden provider/model |
| 413 | Body exceeds limit |
| 429 | Tenant/app quota or admission limit (with retry guidance where meaningful) |
| 502 | Upstream provider error |
| 503 | Required policy/detector unavailable, expired config or system overload |
| 504 | Deadline exceeded |

Proposed error shape: {"error":{"code":"policy_blocked","message":"Request blocked by security policy","request_id":"req_demo"}}. Do not expose raw matched text, upstream bodies or credentials. Differentiate invalid upstream credentials in sanitized metadata without leaking them.

For streaming, document SSE schema, terminal policy errors, size/lifetime limits and disconnect semantics before implementation; do not advertise streaming until verified.
