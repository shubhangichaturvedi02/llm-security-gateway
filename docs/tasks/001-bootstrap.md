# Task 001 — Bootstrap the Go gateway

Status: planned.

## Objective

Establish an executable Go HTTP service with a deterministic, tested liveness endpoint and a minimal package structure. This is the foundation for the gateway request pipeline.

## Acceptance criteria

- Initialize the Go module using the actual canonical repository path, after verifying the Git remote. Select a supported Go language version.
- Use standard net/http with an explicit mux and handler factory; no third-party dependencies.
- GET /healthz returns HTTP 200, application/json, and {"status":"ok"}.
- POST /healthz returns HTTP 405; unknown paths return HTTP 404. Document supported HEAD semantics.
- Server binds to loopback by default and defines reasonable timeouts. Startup errors are handled; logs contain no secrets.
- Unit tests invoke the handler with httptest.NewRequest and httptest.NewRecorder, asserting status, content type and parsed JSON. No listening socket needed for these tests.
- Formatting, vet, unit and race tests pass where supported. Record actual verification results.
- README and implementation status reflect the verified behavior; review the diff before commit.

## Implementation

1. Review the first increment of [LLD](../architecture/LLD.md) and confirm the module path from `git remote -v`.
2. Initialize the Go module if no go.mod exists. The module path must match the confirmed canonical repository URL (without https:// or .git).
3. Create cmd/gateway/main.go, internal/gateway/http.go and internal/gateway/http_test.go.
4. Implement the handler and table-driven tests. Keep process lifecycle in main.
5. Run formatting, vet, tests and race checks; run the service locally with `go run ./cmd/gateway` and verify `curl -i http://127.0.0.1:8080/healthz`.
6. Review failure paths and document that liveness does not establish readiness.
7. Update the documentation and propose a commit: `feat(gateway): bootstrap HTTP server and health endpoint`.

## Out of scope

Provider integration, database, external services, authentication, rate limiting and all streaming features. These are separate increments.
