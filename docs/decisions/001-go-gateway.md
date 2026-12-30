# ADR-001 — Core gateway and API abstraction
Status: proposed technical direction.

Context: network-intensive service; owner knows Python and wants Go depth. A common API reduces provider-specific client coupling.

Alternatives: Python/FastAPI (fast development, strong ML ecosystem); Rust (memory safety and performance, higher learning cost); transparent provider-native proxy (less translation, client remains provider-specific).

Decision: begin with Go standard net/http and a small unified text-message contract, mock adapter first. Use provider adapters to map supported parameters explicitly. Exact OpenAI compatibility is not a goal until validated. Python ML service later only with a demonstrated need.

Consequences: learn Go networking, contexts and concurrency, but incur translation and feature mismatch costs. Preserve provider-specific restrictions rather than silently dropping fields.
