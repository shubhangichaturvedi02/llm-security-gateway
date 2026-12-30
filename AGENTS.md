# Engineering guidelines

## Project scope

Build and maintain an LLM security gateway with a unified provider API, tenant-scoped policies, explicit enforcement and observable request processing. Consult README.md, ROADMAP.md, PROGRESS.md and the relevant requirements, architecture, ADR and task documents before making changes. The target architecture is not a dependency installation list.

## Development workflow

1. Verify the repository root and Git status. Preserve existing unrelated changes.
2. Define acceptance criteria and review relevant high-level and low-level designs before implementation.
3. Record material architectural decisions in an ADR: context, alternatives, decision, consequences and status.
4. Implement the smallest coherent change. Use the Go standard library where appropriate; justify dependencies and service boundaries.
5. Add or update tests alongside source changes. Run formatting, vet, targeted and complete tests, race checks where supported, and relevant integration checks. Report actual results and any skipped tests.
6. Review correctness, security, error paths, performance and maintainability. Refactor when justified.
7. Update public documentation and implementation status to match verified behavior.

## Go conventions

- Use meaningful package boundaries, explicit dependencies and narrow consumer-owned interfaces. Avoid unnecessary abstraction.
- Keep composition and process lifecycle separate from request handlers. Handle and wrap errors appropriately; sanitize client-facing errors.
- Propagate context cancellation and deadlines; bound payloads, timeouts, concurrency and queues.
- Use table-driven tests, httptest, and appropriate race, fuzz, integration and benchmark tests.
- Prefer validated immutable configuration snapshots and safe atomic replacement when concurrent access is introduced.
- Add third-party dependencies only with an explicit engineering justification.

## Security and change management

- Use synthetic test data. Never commit secrets, credentials, real personal/customer data or proprietary code.
- Exclude authorization headers, provider keys, raw prompts, raw responses and sensitive detector values from logs and audit events.
- Derive tenant identity from authenticated credentials; enforce mandatory policy constraints and safe failure behavior.
- Restrict upstream traffic to approved endpoints, with safe header handling, redirects, transport and deadlines.
- Document detector limitations and streaming trade-offs. Do not claim comprehensive prompt injection prevention or compliance certification.
- Follow branch-based development, review diffs and use meaningful conventional commits. Do not stage, commit, push, change visibility or perform destructive Git operations without maintainer approval.
