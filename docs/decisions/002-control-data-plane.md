# ADR-002 — Control plane and data plane
Status: agreed target direction; implementation sequencing proposed.

Context: administration and live inference have different workloads and failure requirements. Independent deployments enable separate scaling and failure domains.

Alternatives: single monolith; modular monolith; separate independently deployed services.

Decision: target two Go services with no synchronous control-plane dependency per request, using versioned local snapshots. Start with one gateway executable and static configuration; extract and implement control-plane service after a tested vertical slice. Advanced Python detection service is later, not required to justify microservices.

Consequences: independent scaling and potential graceful degradation; configuration consistency, network auth, monitoring and deployment complexity. Separate services alone do not guarantee isolation.
