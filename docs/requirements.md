# Requirements baseline

Status: proposed implementation baseline, derived from design discussion on 30 December 2026. Product choices agreed in discussion are preserved; sequencing and technical targets are proposed, not measured.

## Actors and problem

- Organisation administrator configures applications, mandatory policies, quotas and access.
- Application developer integrates a client with the common gateway API.
- Security/operator reviews tenant-scoped findings, health and performance.
- LLM provider executes approved inference requests.

Constraints: public portfolio, synthetic data only, approximately one development hour/day for the initial 15-day milestone. No model training or chatbot product. The gateway controls only traffic routed through it.

## Release definitions

- **S0 — Bootstrap:** executable Go HTTP service and health test.
- **S1 — 15-day vertical slice:** unified API, mock provider, minimal static tenant/application configuration, application authentication, simple policies/detection, non-streaming response checks, redacted audit events; one actual provider and SSE passthrough only if core checks pass. A local demonstration, not deployed SaaS.
- **M — Full MVP:** multi-tenant control/data-plane product, BYOK provider adapters, mandatory and application policies, configurable request/response inspection including bounded streaming, configuration distribution, quotas and durable operational requirements.
- **L — Later:** advanced ML detectors, Kafka event processing where justified, full dashboard and larger-scale operations.

The user's requested multi-tenancy, microservices, streaming and configurable modes remain full-MVP requirements. They are not removed merely because S1 is smaller.

## Functional requirements

| ID | Requirement | Earliest milestone |
|---|---|---|
| FR-001 | Register multiple client applications. | M (static config S1) |
| FR-002 | Organisation-level security policies. | S1 static subset; M managed |
| FR-003 | Application-specific security policies. | S1 static subset; M managed |
| FR-004 | Applications cannot weaken mandatory organisation policies. | S1 |
| FR-005 | Resolve effective policy before LLM processing. | S1 |
| FR-006 | Separate detection and enforcement. | S1 |
| FR-007 | Configurable actions: ALLOW, BLOCK, MASK, FLAG. | S1 |
| FR-008 | Validate action compatibility with detector capabilities. | S1 |
| FR-009 | Enforce mandatory restrictions on actions. | S1 |
| FR-010 | Support multiple security detectors. | S1 |
| FR-011 | Evaluate all applicable detectors by default, within resource/deadline bounds. | S1 |
| FR-012 | Evaluate original content; aggregate findings before enforcement. | S1 |
| FR-013 | Blocking takes precedence over forwarding/transformation. | S1 |
| FR-014 | Record findings without raw sensitive values. | S1 |
| FR-015 | Configure detector failure behaviour; mandatory policy cannot be weakened. | S1 basic; M managed |
| FR-016 | Distinguish PASS, VIOLATION, ERROR. | S1 |
| FR-017 | Detector timeouts under overall evaluation deadline. | S1 |
| FR-018 | Record detector failures. | S1 |
| FR-019 | Application-supplied provider credentials (BYOK). | S1 if real provider; M |
| FR-020 | Independent gateway/application authentication. | S1 |
| FR-021 | Provider credentials restricted to intended provider. | M (S1 if real provider) |
| FR-022 | Never persist provider credentials. | S1 onward |
| FR-023 | Never expose credentials in logs, traces, audit or errors. | S1 onward |
| FR-024 | Incoming request inspection. | S1 |
| FR-025 | Outgoing response inspection. | S1 |
| FR-026 | Independently configure request/response policies. | S1 |
| FR-027 | Streaming and non-streaming responses. | M (passthrough spike S1) |
| FR-028 | Cross-chunk detection for explicitly supported bounded detectors. | M |
| FR-029 | Terminate active stream on blocking decision; previously released output cannot be retracted. | M |
| FR-030 | Cancel upstream on client disconnect. | S1 |
| FR-031 | Configurable PASSTHROUGH, BUFFERED, STRICT response modes. | M |
| FR-032 | Validate detector compatibility with inspection mode. | M |
| FR-033 | Do not bypass mandatory policies via mode selection. | M |
| FR-034 | Response buffer size and processing limits. | S1 non-streaming; M streaming |
| FR-035 | Support multiple organisations (tenants). | S1 configured; M managed |
| FR-036 | Associate every app with a tenant. | S1 |
| FR-037 | Tenant isolation across all operations. | S1 onward |
| FR-038 | Per-tenant and per-app quotas. | M (local limits S1 optional) |
| FR-039 | Tenant-specific audit records. | S1 redacted; M durable |
| FR-040 | Unified, provider-neutral API and normalized response. | S1 |
| FR-041 | Provider adapter with mock first and at least one real integration. | S1 mock; M real |
| FR-042 | Versioned policy snapshots, expiry and update reconciliation. | M |
| FR-043 | Basic PII and prompt-risk detectors; disclose false positives/negatives. | S1 |
| FR-044 | Independent control and data plane deployments. | M |
| FR-045 | Token usage, provider latency and error metadata where available. | M |
| FR-046 | Administrative authentication/authorization and gateway-key issuance/revocation. | M |
| FR-047 | Provider/model allowlist and per-tenant model access. | S1 static; M managed |
| FR-048 | Provider fallback, budget accounting and advanced ML evaluation. | L; separate design required |

FR-040 onward consolidates capabilities previously discussed or implied; it is proposed, not additional user-approved scope.

## Non-functional requirements

| ID | Requirement | Validation |
|---|---|---|
| NFR-001 | Basic inspection overhead p95 <= 100 ms target | Benchmark on specified local workload; exclude provider delay |
| NFR-002 | 100 requests/s initial design target | Load test with mock delay and reported hardware |
| NFR-003 | 99.9% availability aspiration | Define measurement window and deployment before treating as SLO |
| NFR-004 | Horizontal scalability | Demonstrate isolated instances and shared quota correctness |
| NFR-005 | Security: tenant isolation and secret minimisation | Adversarial tests; threat model |
| NFR-006 | Graceful degradation with valid, unexpired snapshots | Simulate control failure and expiry |
| NFR-007 | Structured redacted logs, metrics and later traces | Inspect telemetry under success/failure |
| NFR-008 | Concurrent independent detectors where beneficial | Compare benchmarks and cancellation |
| NFR-009 | Global and detector-specific concurrency bounds | Saturation tests |
| NFR-010 | Bounded task queues | Overload and memory tests |
| NFR-011 | Queue and execution deadlines | Timeout and cancellation tests |
| NFR-012 | Backpressure and load shedding | Verify rejection without unbounded queue growth |
| NFR-013 | Per-tenant limits to prevent monopolisation | Noisy-neighbour test |
| NFR-014 | Fair work-conserving scheduling | Round-robin dispatch tests |

Initial design assumptions: 10 tenants, 50 apps, 100 requests/s, 500 open streams; future exploration: 1,000 tenants, 10,000 apps, 10,000 requests/s, 20,000 streams. Not capacity guarantees. Latency micro-targets (hypotheses): auth and cached resolution <=5 ms each, distributed limit <=10 ms, basic detection <=30 ms, advanced detection <=300 ms (separate class of service). Avoid treating these as commitments before profiling.

## S1 acceptance criteria

1. Run locally without paid keys; a mock returns a deterministic normalized response.
2. Authentication determines tenant/app identity; spoofed tenant metadata cannot change it.
3. An email rule can mask fictional input and a basic injection-risk rule can block; multiple findings recorded, BLOCK wins, mock not called on blocked requests.
4. Configuration rejects unsupported combinations and mandatory-policy overrides; invalid/failed required evaluation blocks.
5. Request and non-streaming response policies can differ; response blocked content is never sent.
6. Requests, buffers and timeouts bounded; upstream cancellation propagated for supported adapters.
7. Audit records include IDs, rule type, action and duration, no raw prompt/response/keys.
8. Unit/integration tests run and README explains setup, measured limitations and next steps.
9. Real provider integration and SSE passthrough are stretch goals, never prerequisites for offline demo.

## Full-MVP release gate

Managed tenant/application/auth lifecycle, versioned configuration update and expiry, shared quota enforcement, complete documented streaming modes and compatibility rules, tenant isolation tests, sensitive-data exclusion tests, bounded response and task queues, detector failure tests, operational metrics and load results must be demonstrated before calling this a full MVP. No production compliance or attack-prevention guarantees.
