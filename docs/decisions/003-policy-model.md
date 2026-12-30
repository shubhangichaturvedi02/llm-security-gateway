# ADR-003 — Hierarchical configurable policies
Status: agreed direction.

Context: different applications need different controls; a tenant's mandatory policies must remain binding.

Alternatives: global fixed policy; free app override; hierarchical policy with validated overrides.

Decision: tenant mandatory policies constrain app-specific policies; detectors identify findings and failure, enforcement selects ALLOW/FLAG/MASK/BLOCK. Evaluate all applicable detectors on original input within deadlines; aggregate before transforming. BLOCK wins. Failure behaviour configurable only within mandatory bounds; required detector failures default to block. Validate action compatibility. Apply separate request/response policies.

Consequences: flexible policy product with explicit misconfiguration and conflict tests; more policy resolution logic and possible latency. Do not expose raw findings.
