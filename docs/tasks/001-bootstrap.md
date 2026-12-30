# Task 001 — Bootstrap the Go gateway

Status: ready for design review. No implementation currently exists.

## Objective

Create the first executable and one tested HTTP endpoint. Learn module/package boundaries, HTTP lifecycle and unit testing before introducing any LLM dependency.

## Acceptance criteria

- Initialize Go module using repository module path github.com/Shubhangi02/llm-security-gateway; choose a compatible Go directive after verifying local toolchain.
- Use standard net/http with an explicit mux and handler factory, no third-party dependency.
- GET /healthz yields 200, content type application/json, body {"status":"ok"}.
- POST /healthz returns 405; unknown endpoint returns 404; document HEAD behaviour.
- Local server defaults to loopback; reasonable server timeouts defined. Startup error reported; no secrets in logs.
- Unit tests invoke handler via httptest.NewRequest / NewRecorder and assert status, content type and parsed JSON. No real listener needed.
- go fmt, go vet, go test, and race tests pass where supported; record actual results.
- README and PROGRESS updated; review diff before proposing commit. No automatic stage/commit/push.

## Implementation steps

1. Read initial LLD, then discuss why the module path matches the repository and how package visibility works in Go.
2. In the actual repository, run `go mod init github.com/Shubhangi02/llm-security-gateway` after checking there is no go.mod already.
3. Create cmd/gateway/main.go and internal/gateway/http.go, then internal/gateway/http_test.go. Keep the handler constructor simple.
4. In pair mode, discuss how http.Handler, ServeMux and HandlerFunc collaborate, then write tests before or alongside the handler.
5. Run tests. Start server: `go run ./cmd/gateway`; in another terminal, `curl -i http://127.0.0.1:8080/healthz`. Stop with Ctrl+C.
6. Review code and failure paths. Discuss why liveness is not readiness, why future SSE needs intentional timeouts, and what httptest does.
7. Propose a commit `feat(gateway): bootstrap HTTP server and health endpoint` after the baseline documentation commit.

## Learning checkpoint

Explain the Go HTTP handler contract in your own words and compare it with Django or FastAPI routing. Why should the test not depend on an actual TCP listener? What does main do that the handler should not?

## Deferred

Provider integration, real credentials, Docker, Redis, Kafka, PostgreSQL, ML detectors, management API and all streaming. This is the first small engineering increment, not a complete security gateway.
