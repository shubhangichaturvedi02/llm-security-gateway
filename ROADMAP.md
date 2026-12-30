# Product roadmap

The project is in active design and implementation planning. Versions below describe planned product increments; none are released yet. Release gates depend on verified functionality, not dates.

| Release | Scope | Exit criteria |
|---|---|---|
| v0.1 — Gateway foundation | Go HTTP service, health endpoint, request/response schema and provider abstraction; offline mock | HTTP and provider contract tests; deterministic local single-provider flow |
| v0.2 — Policy and security engine | Static tenant/app identity, mandatory policy resolution, input and non-streaming output checks, redacted security events | Auth/tenant isolation, policy precedence, detection/enforcement, error and cancellation tests; offline end-to-end demo |
| v0.3 — Access and provider management | Real provider integration with BYOK, provider/model allowlist, local quota controls, application key lifecycle design | Sanitized upstream errors, allowed destinations, credential redaction and quota tests |
| v0.4 — Control plane | Independent service, persistent tenant/application/policy administration, versioned snapshots, secure configuration distribution and expiry | Tenant-scoped admin authorization, missed-update/reconciliation and hard-expiry tests |
| v0.5 — Streaming | SSE handling; PASSTHROUGH, BUFFERED and STRICT response modes | Documented compatibility, cross-chunk checks for supported detectors, buffer limits, cancellation and stream failure tests |
| v0.6 — Distributed resource management | Shared quotas, bounded concurrency and queues, backpressure and fair scheduling | Multi-instance quota tests, overload/cancellation and tenant fairness measurements |
| v0.7 — Security event pipeline | Durable redacted audit events; Kafka if replay and independent consumers justify it | Delivery/failure semantics, retention, tenant isolation and idempotency verified |
| v0.8 — Observability and performance | Structured logs, metrics, traces where appropriate, repeatable load/evaluation benchmarks | Documented results, limitations and reproducible workload |
| v1.0 — Release candidate | Deployable system, integration/security verification, operational documentation | Review the full MVP gate in docs/requirements.md; no production-readiness claim without independent validation |

## Requirement milestone mapping

- S0 (bootstrap): first task within v0.1.
- S1 (offline vertical slice): v0.1–v0.2, with a real provider and SSE passthrough only as optional early work if the core gate is met.
- M (full MVP): v0.3–v1.0, with scope defined in the requirements baseline.
- M1–M5: real provider (v0.3); control plane (v0.4); distributed resource management (v0.6); streaming (v0.5); durable events/operations (v0.7–v1.0).
- L (future): ML-based detection service, advanced provider fallback and budget accounting, comparative guardrails evaluation, dashboard, Kubernetes and larger-scale optimization where justified.

## Definition of done

A release increment requires reviewed acceptance criteria, relevant design updates, automated tests, formatting and static checks, security/failure-path review, actual test and benchmark evidence when applicable, and updated documentation. Planned features must not be described as implemented or released.
