# ADR-001 — Core gateway and API abstraction
Status: proposed technical direction.

Context: the gateway is primarily a network-intensive, concurrent HTTP service. A common API reduces provider-specific client coupling; a lightweight standard-library implementation minimizes runtime and dependency overhead.

Alternatives: Python/FastAPI (fast development, strong ML ecosystem); Rust (memory safety and performance, more implementation complexity for this scope); transparent provider-native proxy (less translation, client remains provider-specific).

Decision: begin with Go standard net/http and a small unified text-message contract, mock adapter first. Use provider adapters to map supported parameters explicitly. Exact OpenAI compatibility is not a goal until validated. Python ML service later only with a demonstrated need.

Consequences: Go provides lightweight concurrency, context propagation and HTTP streaming primitives. A unified API incurs translation and feature-mapping costs. Preserve provider-specific restrictions rather than silently dropping fields.
