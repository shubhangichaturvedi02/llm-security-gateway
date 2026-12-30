# ADR-007 — Bounded concurrency, fair scheduling and infrastructure
Status: agreed resource-control direction; concrete implementation proposed.

Context: security checks vary in cost; slow detectors and tenants can monopolize resources.

Alternatives: unlimited goroutines; single shared pool; bounded detector-specific limits and tenant-aware scheduling.

Decision: enforce global and detector-specific limits, bounded queues with waiting counted toward deadlines, load shed when full, per-tenant queue/concurrency quotas and fair work-conserving scheduling (round robin first). Benchmark before concurrency; S1 may run detectors sequentially. Redis is a candidate for distributed shared quotas, Kafka for durable replayable independent audit consumers when needed; do not add brokers or languages without an explicit requirement.

Consequences: improved resource isolation with scheduling complexity; fairness of task count is not fairness of compute time, and per-instance quotas do not guarantee fleet-wide enforcement. Test cancellation, saturation and tenant starvation; use distributed quotas in full MVP.
