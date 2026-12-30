# Low-level design — first vertical slice

Status: draft for implementation review. This document describes interfaces and boundaries, not existing code. Begin with task 001 and only add packages when a feature requires them.

## 1. Proposed evolving layout

```text
cmd/gateway/main.go       # composition root: configuration, server, process lifecycle
internal/gateway/         # HTTP handlers, request flow, domain contracts
internal/provider/        # concrete mock and real adapters as needed
internal/policy/          # policy resolution and enforcement
internal/detection/       # detector implementations
internal/auth/            # application authentication
internal/audit/           # redacted events
cmd/control-plane/        # full MVP, not in S1
```

Only cmd/gateway and internal/gateway are required for task 001. No empty packages or premature databases. A separate control-plane binary can share a monorepo while remaining independently deployable. Review module boundaries when extracting it.

## 2. Task 001 design

- Composition root loads a local bind address (default 127.0.0.1:8080; configurable when required), constructs an HTTP handler and server with header/read/write/idle timeout defaults, and handles errors.
- Handler builder returns an `http.Handler` from an explicit `http.ServeMux`; tests invoke it with `httptest` without listening on a port.
- GET /healthz returns 200 and JSON {"status":"ok"}. It is liveness only: process can serve HTTP, not proof that dependencies or policy snapshots are ready. Unknown route 404, unsupported method 405. Method semantics including automatic HEAD behaviour should be documented/tested.
- Keep business logic out of main. Start synchronously; add graceful SIGINT/SIGTERM shutdown in a reviewed increment if not completed in this task. Future streaming needs a separate timeout strategy; do not apply a short blanket WriteTimeout to long SSE streams.

## 3. S1 API domain sketch

Types are proposals, not prescribed exact Go definitions.

| Concept | Fields/responsibility |
|---|---|
| ChatRequest | provider, model, messages, optional supported parameters, stream flag |
| Message | role, text content (initial text only) |
| ChatResponse | request ID, content, model, optional token usage |
| Identity | tenant ID, app ID, gateway credential identifier (not raw key) |
| EffectivePolicy | immutable version, validity bounds, request rules, response rules |
| DetectorFinding | rule/detector identifier, category, optional confidence and safe spans; no raw value in audit |
| Evaluation | outcome, findings, sanitized error classification |
| Decision | final forwarding/block action, transformations, flags |
| AuditEvent | IDs, policy version, safe actions, rule IDs, times, usage, failure category |

For S1 start with UTF-8 text messages and explicitly reject unsupported multimodal/tool parameters. Detect across relevant message fields with clear role semantics; do not merge unrelated messages without defining boundaries. Define span coordinate convention (e.g. byte offsets for Go strings, validate UTF-8 boundaries) before implementing masking.

## 4. Proposed interfaces when needed

Define narrow interfaces at the consumer boundary after identifying two implementations or a testing seam. Example conceptual Go signatures (names may change):

```go
type Provider interface {
    Complete(ctx context.Context, request ChatRequest, credential ProviderCredential) (ChatResponse, error)
}

type Detector interface {
    Evaluate(ctx context.Context, input DetectionInput) (Evaluation, error)
}

type PolicyResolver interface {
    Resolve(ctx context.Context, identity Identity) (EffectivePolicy, error)
}

type Auditor interface {
    Record(ctx context.Context, event AuditEvent) error
}
```

ProviderCredential is transient and must not be marshalled by accident. Avoid generic map[string]any when a typed schema suffices. Do not invent interfaces for structs whose only implementation is stable and straightforward. Streaming needs a separately designed closeable iterator/stream contract, not a forced extension of Complete.

Patterns in context:
- Adapter: translate common API into provider-specific format.
- Strategy: detector/action behaviour where interchangeable implementations are needed.
- Dependency injection: explicit construction; test with deterministic fakes.
- Bulkhead: limits isolate slow detector workloads.
- Immutable snapshot: atomic configuration replacement later.
- Transactional outbox: only when durable control/audit event publication requires it.

## 5. Policy evaluation

1. Load immutable tenant and app policy version after authentication.
2. Validate mandatory constraints; reject unknown rules or unsupported actions.
3. Evaluate original messages; collect results and typed failures.
4. Resolve final decision. BLOCK wins; otherwise compose compatible masks and flags.
5. Apply transformations to a copy only when forwarding is permitted.
6. Call adapter with approved request; evaluate the full bounded response separately.
7. Record redacted audit event; return normalized response or sanitized error.

Test policy precedence, mixed actions, failure modes, conflicting spans, and outbound-not-called on input block. More advanced scheduling belongs to later LLD, not task 001.

## 6. Error handling

Use explicit error classes for invalid request, unauthenticated, forbidden, policy block, quota, overload, provider failure and deadline. Map to API status consistently; avoid leaking raw provider errors. Cancellation must propagate to network I/O and queued work. Never silently replace an error with an allowed outcome unless the resolved policy explicitly permits it.

## 7. LLD completion gates

Before each incremental implementation, update relevant interfaces, data model, expected failure handling and acceptance tests. Full tenant DB schema, SSE state machine, fair scheduler, event schema and secret lifecycle remain separate design tasks.
