# Roadmap

One hour/day for implementation, alongside NeetCode and separate LLM learning. Dates are study days, not promises. If a task takes longer, carry it forward rather than skip testing.

| Day | Focus | Deliverable / evidence |
|---|---|---|
| 1 | Setup and baseline documentation | Repo, reviewed requirements, first documentation commit |
| 2 | HLD and slice design review | Scope accepted; ADRs reviewed |
| 3 | Go modules, packages, HTTP lifecycle | Task 001 health endpoint and test |
| 4 | JSON handling, limits, errors | API contract and handler tests |
| 5 | Interfaces, adapter pattern | Mock provider and normalized response |
| 6 | Authentication and context | Static app identity; isolation tests |
| 7 | Configuration and policy inheritance | Effective policy resolver tests |
| 8 | Detectors and findings | Email and prompt-risk detectors; table tests |
| 9 | Enforcement strategy | MASK, BLOCK, FLAG, ALLOW precedence tests |
| 10 | Failure and deadlines | Error/fail-closed tests, cancellation |
| 11 | Outgoing non-streaming inspection | Response block/mask tests |
| 12 | Redacted audit and resource limits | Log assertions and body bounds |
| 13 | End-to-end and CI | Repeatable offline integration suite |
| 14 | Refactor and evaluate | Small synthetic dataset, report detection metrics |
| 15 | Document and demo | Reviewed first release candidate; real provider or SSE only if spare time |

## After the first slice

- **M1:** Real provider adapter with transient BYOK, approved HTTPS endpoint, model allowlist, error mapping, usage and timeout tests.
- **M2:** Extract control plane as a separate Go executable, PostgreSQL-backed administration, scoped admin auth, hashed app key verification, immutable policy snapshots, monotonic version, reconciliation and hard expiry.
- **M3:** Redis shared quotas, concurrency control and fair bounded scheduling. Add distributed load tests.
- **M4:** SSE parsing and three response modes; bounded detector-compatible buffering, strict non-streaming equivalence, disconnect cancellation and security tests.
- **M5:** Durable audit pipeline, event semantics/outbox design, Kafka if independent consumers and replay justify it; monitoring, deployment and hardening.
- **Later:** Python detection service, semantic evaluation, Kubernetes, dashboard, advanced provider routing, cost budgets and comparative Bedrock experiment.

M1–M5 are milestones, not assigned durations. Independently deployable control/data planes and streaming are still requirements for the full MVP.

## Definition of done

Each increment has reviewed requirements, relevant design and tests; formatting and vet clean; failure paths considered; doc updates; actual commands/results recorded; commit reviewed by owner. Do not mark any feature implemented solely because a document describes it.
