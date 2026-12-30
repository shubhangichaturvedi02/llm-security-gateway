# High-level design

Status: baseline for review. Product choices reflect discussion; specific infrastructure and numerical defaults require validation.

## 1. System boundaries

The gateway is a data plane in the critical LLM request path, not a model host. It exposes a common API, authenticates applications, resolves policies and quotas, applies input/output checks, and calls approved providers through adapters. A separate control plane manages organisations, apps, keys, policies and quotas. Keep these boundaries even when the first slice uses static configuration instead of a running control plane.

```mermaid
flowchart LR
    Admin[Admin] --> CP[Control plane]
    CP --> DB[(PostgreSQL)]
    CP -. authenticated versioned snapshots .-> DP
    Clients[Client applications] --> LB[HTTPS entrypoint]
    LB --> DP[Data plane replicas]
    DP --> AP[Auth and policy resolver]
    DP --> RL[Rate limit and admission]
    DP --> SE[Detection and enforcement]
    DP --> PA[Provider adapters]
    PA --> LLM[Allowlisted providers]
    RL -. shared counters .-> R[(Redis)]
    SE -. later .-> ML[Python detection service]
    DP -. redacted events .-> Audit[Audit pipeline]
    Audit -. if justified .-> K[Kafka]
```

Target deployment: separate executables and independently scalable service instances. Initial S1 deployment: one data-plane executable, static versioned configuration and local mock adapter. No DB, Redis, Kafka or Python required for first tasks.

## 2. Request processing

```mermaid
sequenceDiagram
    participant C as Client
    participant G as Gateway
    participant P as Policy snapshot
    participant D as Detectors
    participant L as Provider
    C->>G: Gateway key + provider key + request
    G->>G: Bound body, authenticate and resolve tenant/app
    G->>P: Select valid, unexpired effective policy
    P-->>G: Immutable policy version
    G->>G: Check provider/model access and quota
    G->>D: Evaluate original content (within deadlines)
    D-->>G: Findings and failures
    G->>G: Enforce mandatory policies and actions
    alt Block or required failure
        G-->>C: Sanitized error
    else Allow or mask
        G->>L: Normalized approved request and transient provider key
        L-->>G: Response or stream
        G->>G: Apply response mode and policy
        G-->>C: Approved output or safe terminal error
    end
    G->>G: Emit redacted result metadata
```

Authenticate before expensive work. Validate request shape and declared size first or concurrently with cheap auth, without consuming unlimited body. Every request pins an immutable, validated policy snapshot. Version changes affect subsequent requests. Define revocation and long-stream policy expiry separately; a stream cannot be allowed to run indefinitely under expired mandatory policy.

## 3. Control plane and tenancy

Conceptual domain objects: Tenant, Application, GatewayCredential (key identifier, one-way verifier, revoked/expiry metadata), PolicySet (tenant/app scope, direction, version, mandatory rules), ProviderGrant, Quota and AuditEvent. Tenant ownership is server-derived from the authenticated key; never trust a request's self-asserted tenant identity. Admin APIs need tenant-scoped authentication/authorization and cross-tenant tests; their implementation is deferred to M2.

PostgreSQL is the proposed persistent store. Prefer tenant-scoped query predicates and compound keys/foreign keys; consider row-level security as defense in depth after a concrete schema review. A shared logical database is a proposal, not an approved multi-tenant security guarantee. Generated app keys must be high-entropy, revocable, shown once and never stored as raw tokens. Static S1 configuration should reference env-provided test keys or verifiers, not tracked secrets.

## 4. Configuration consistency and failure isolation

Control plane is authoritative. Data plane bootstrap authenticates to fetch a complete versioned snapshot (future design must define secure transport and identity). No synchronous control-plane request per inference request. A notification is a hint to reconcile; it is not proof of freshness. Apply only validated newer versions, atomically swap snapshots, and pin version per request. Periodic reconciliation ensures missed notifications are discovered. Use a monotonic version per relevant policy scope and a clear server-defined validity/freshness window; when expired and unable to refresh, reject rather than use indefinitely stale policy. Key revocation must share the same bounded freshness mechanism. Strict immediate revocation is not guaranteed; document the bound and choose short expiry as necessary.

Future proposals: authenticated polling first; add Redis Pub/Sub hints if justified by update latency; Kafka for durable multi-consumer audit events, not necessarily per-replica invalidation. If events must be published reliably from DB transactions, use an outbox plus idempotent consumers. Notification outages should not extend validity. No indefinite fail-open.

## 5. Detection and enforcement

Detectors return PASS / VIOLATION / ERROR plus structured findings. Policies map findings and failure to actions. Execute all applicable detectors on original content where possible within the deadline; do not apply transformations until evaluation completes. BLOCK overrides MASK / FLAG / ALLOW. FLAG and MASK may coexist; audit both. Apply validated non-overlapping masking spans or use a deterministic overlap resolution strategy; re-check introduced output where required. Incompatible actions/modes are configuration errors. Mandatory policies cannot be weakened; proposed default is fail-closed on required detector error. Detector outputs are signals, not guarantees.

Use simple rule-based detectors first, with finite test cases and explicit limitations. Consider Python service only when ML libraries offer a real benefit. Avoid sending raw content to external detection services by default; document data flows and privacy controls before enabling any.

## 6. LLM provider adapters and BYOK

Gateway application key authenticates the client; provider key authorizes only the designated upstream. Keep provider credentials request-scoped, never persist/cache them; exclude from logs/metrics/errors. Client must be a trusted server-side application (do not embed keys in an end-user browser). Use TLS except explicit loopback offline mode. Fixed allowlisted provider HTTPS endpoints; never accept arbitrary base URLs/redirects that could forward keys to another host. Do not forward incoming headers wholesale. Disable or validate redirects and copy only expected headers. Use timeouts, limited response size and cancellation; do not retry non-idempotent inference blindly (billing/side effects). Common API supports a deliberately limited subset of features; adapters reject unsupported parameters explicitly. Provider-specific compatibility claims must be tested.

## 7. Streaming

For full MVP, use SSE or a documented equivalent at the provider boundary; treat transport chunking and JSON/SSE framing separately from text chunks. Parse incrementally and handle UTF-8 boundaries. Use bounded buffers, overall stream lifetime and upstream cancellation.

- PASSTHROUGH: only allowed when resolved output policy permits no inspection.
- BUFFERED: only for explicitly supported incremental detectors with documented maximum lookahead/match span; hold a sufficient suffix before release. Buffer limit exhaustion, unsupported content or ambiguous detection must follow required fail-closed policy or a compatible strict path before release. Previously released content cannot be revoked. Test arbitrary splits, at EOF, overlapping findings, malformed events, and backpressure.
- STRICT: collect bounded complete response and inspect before releasing; no real-time token delivery. Reject oversized responses. If stream-formatted output is requested, emit it only after full validation or reject the incompatible contract.

A policy requiring whole-response context must not use buffered or passthrough delivery. A midstream block may occur after headers/partial content were delivered; do not attempt to change HTTP status after headers, emit documented sanitized terminal stream event where feasible and close/cancel. Document trade-offs and measure TTFT plus per-chunk overhead.

## 8. Resource management

For the initial slice use request body limits and deadlines; sequential detectors are acceptable until benchmarks justify concurrency. Full MVP: global admission limit, per-detector concurrency/queue limits, per-tenant queue and active-job limits and round-robin dispatch among active tenants. Waiting, cancellation and execution count against request deadlines. Skip expired queued jobs; reject overload with a clear error. Fairness is per-instance unless a distributed mechanism is implemented and verified; Redis can coordinate tenant/app quotas, not replace scheduling. Round robin guarantees dispatch turns, not equal CPU cost. Measure variable-cost tasks and consider weighted/deficit scheduling later.

## 9. Observability and durability

Log request ID, tenant/app identifiers, policy version, provider/model, outcomes, rule IDs, timing and usage counts if available. No raw content, secret material or high-cardinality metric labels containing user data. Sanitize upstream errors. Distinguish allowed/blocked/failed/overloaded. Basic local logs are a learning implementation; durable auditing later needs explicit delivery guarantees, retention and failure policy; do not claim audit compliance. For mandatory audit delivery, define fail-closed requirements before forwarding traffic.

## 10. Risks and open decisions

- Provider/API selection and exact contract compatibility, model IDs, credential types.
- Config transport, secure bootstrap, policy/key freshness bound and expiry for long streams.
- Admin authorization model, database schema and isolation defense.
- Detector compatibility, finite match boundaries, Unicode offsets, false positives and negatives.
- Durable event publication, retention and behaviour on audit failure.
- Operational SLO workload, hardware, security verification and deployment.
- Project license.

None of these should block task 001. Resolve at the feature milestone and write an ADR when material.
