# Testing strategy

Tests demonstrate behaviour, not production security certification. Add tests alongside each change; keep deterministic offline tests independent of real provider credentials.

| Level | Examples | Tool |
|---|---|---|
| Unit | Policy resolution, action precedence, detector outcomes, masking, auth | Go testing; table-driven |
| HTTP | Health, schema, status, body bounds, auth, redacted errors | net/http/httptest |
| Integration | Mock end-to-end, blocked input never forwarded, output inspection, config expiry, tenant scope | Local deterministic fakes; actual dependencies later |
| Security | Synthetic secret-canary logs, mandatory override, split boundary, SSRF, invalid upstream frames | Table tests, fuzz/property tests |
| Concurrency | Cancellation, bounded queues, overload, fairness, immutable snapshot updates | go test -race, controlled test channels |
| Performance | p50/p95/p99, throughput, TTFT, queue depth, CPU/memory, overhead | Go benchmarks; k6 later |
| Provider contract | Adapter-specific response/errors, credentials never forwarded on redirect | httptest fake provider; opt-in live test later |

For initial code, run from module root:
```sh
go fmt ./...
go vet ./...
go test ./...
go test -race ./...
```
Race detector support depends on platform/toolchain. If unavailable, report not run. Add coverage report when useful; coverage is not a security metric. CI should repeat commands on a pinned supported toolchain after first tests exist.

## Security evaluation

Create labeled fictional prompts with expected actions and rule categories, maintain a separate held-out set when tuning, include benign lookalikes and edge cases. Report dataset size and composition, TP/FP/TN/FN, precision, recall, false-positive rate and false-negative rate with clear denominators. For masking, assess spans and unintended removals. Evaluate streaming against arbitrary split points. Do not tune and report on the same examples as if unbiased.

## Benchmark methodology

Measure direct mock-provider request vs same workload through gateway. Record hardware, Go version, concurrency, payload sizes, provider mock delay, warm-up, duration, errors/timeouts and separate pre-provider overhead, response overhead, TTFT. Never compare unlike workloads; report failures as well as successful latency. Targets in requirements are unverified.

## First acceptance tests

Task 001: GET /healthz 200, JSON/status/content-type; unknown route 404; POST /healthz 405; optional HEAD semantics as documented. Use independent tests and no network port. No tests have been executed yet; task 001 establishes the first automated checks.
