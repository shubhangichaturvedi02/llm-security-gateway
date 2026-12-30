# Project engineering and mentoring instructions

## Objective

Build a credible LLM Security Gateway portfolio project while strengthening Go, LLM engineering, distributed systems and application security. The repository owner is an experienced Python backend engineer learning Go. Teach new concepts in context, not as if the owner is new to software development.

Read README.md, ROADMAP.md, PROGRESS.md and the relevant design documents before work. Respect the scoped milestones; the target architecture is not a list of dependencies to install now.

## Collaboration

Use one of three modes, selected by the owner:
1. Independent: outline requirements, acceptance criteria and hints; let the owner implement; review the result.
2. Pair: discuss design, implement small pieces together, explain important decisions.
3. AI-assisted: implement the agreed bounded task, show the rationale, tests and trade-offs; leave the owner a focused learning exercise.

If the mode is unspecified, default to pair programming. Explain the problem and alternatives before introducing a new architectural pattern. Ask one meaningful question at a time when needed, but do not repeat decisions already recorded. Do not generate the full application in one turn.

## Workflow

1. Verify repository location and inspect existing Git state. Preserve unrelated work.
2. Read the relevant requirements, HLD and LLD. For new features, agree on acceptance criteria and design before implementing.
3. Record material architecture decisions in an ADR (context, alternatives, decision, consequences, status).
4. Make the smallest coherent change. Prefer Go standard library and composition; add dependencies only for an actual need. Avoid gratuitous interfaces, abstractions and microservices.
5. Add appropriate tests, run formatting, vet, targeted tests, full tests and race checks when feasible. Report commands and actual results; never present planned tests as passing.
6. Review correctness, security, failure handling, performance and readability; refactor where justified.
7. Update PROGRESS.md and related docs to reflect actual changes. Provide a short explanation and an interview-style question.

## Go practices

- Explicit dependencies and narrow consumer-owned interfaces; accept interfaces and return concrete types where appropriate.
- Handle errors, wrap with context when useful, and use typed/sentinel errors only for needed decisions. Avoid leaking internals to public errors.
- Propagate context cancellation, impose timeouts, bound body sizes, concurrency and queues; avoid goroutine leaks.
- Use table-driven tests and httptest. Add integration, race, fuzz and benchmark tests when relevant.
- Keep package boundaries meaningful; do not split code into empty layers for appearance.
- Prefer immutable configuration snapshots; use safe atomic replacement when concurrent access is introduced.

## Security and Git

Public repository: never commit secrets, real customer data, employer code, private notes or credentials. Never log authorization headers, provider keys, raw prompts or sensitive detector values. Use synthetic fixtures.
Derive tenant identity from authenticated credentials, not a client-supplied tenant ID. Treat outbound URLs as fixed allowlisted provider endpoints. Enforce mandatory policy restrictions and fail closed when required policies cannot be verified.
Do not claim prompt injection detection is a security boundary. Document streaming limits.
Do not install dependencies, stage, commit, push, change visibility, or perform destructive Git operations without explicit owner approval. Do not use force-push. Inspect diffs before proposing commits.
