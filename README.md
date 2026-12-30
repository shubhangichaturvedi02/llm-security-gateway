# LLM Security Gateway

A security-first gateway for applications that use large language models. It provides a common integration layer for approved LLM providers, centralized security policies, application-level controls and tenant-aware monitoring.

**Development status:** Design baseline. The features below are planned; no application functionality has been implemented or validated yet.

## What problem does it solve?

Organizations running multiple AI applications often duplicate provider integration, authentication, sensitive-data checks, rate limits and logging. This creates inconsistent security controls and fragmented visibility.

The gateway introduces a common entry point where traffic can be authenticated, inspected and governed before reaching an approved LLM provider, with configurable inspection of generated responses.

```mermaid
flowchart LR
    A[AI applications] --> G[LLM Security Gateway]
    Admin[Organisation admins] -. manage policies .-> G
    G --> P[Approved LLM providers]
    G -. redacted audit events .-> Ops[Security and operations]
```

## Planned product capabilities

| Feature | Description |
|---|---|
| Unified LLM API | Common text-chat contract and provider adapters |
| Multi-tenancy | Organization and application isolation, credentials and quotas |
| Authentication and BYOK | Independent gateway authentication; transient app-supplied provider credentials |
| Policy engine | Mandatory organization policies and configurable application rules |
| Request inspection | PII and prompt-risk detection with configurable actions: allow, block, mask or flag |
| Response inspection | Independent output security policies |
| Streaming control | Passthrough, bounded buffered and strict full-response modes |
| Configurable failure handling | Detector deadlines and policy-governed responses to failure |
| Resource management | Rate limits, bounded concurrency, backpressure and fair scheduling |
| Control plane | Tenant/application administration and versioned policy distribution |
| Security audit and observability | Redacted findings, usage metadata, latency and operational metrics |

The initial delivery is a small, offline mock-backed gateway. The full MVP adds real provider integration, managed configuration, streaming, shared quotas and durable operations. See the [Product Requirements Document](docs/PRD.md) for a complete feature catalogue, representative use cases, and product boundaries.

## Example use case

An organization configures its AI application to mask supported email address matches and block prompt-risk signals identified by its security policy. The gateway authenticates the application, resolves its policy, evaluates the original input, applies the required action, and calls an approved provider only when the request is allowed. It then applies the configured response policy and records redacted outcome metadata.

These controls reduce exposure to detectable risks; they do not guarantee detection of all malicious prompts or sensitive information.

## Intended architecture

```mermaid
flowchart TB
    Admin[Organisation administrator] --> CP[Control plane - Go]
    Client[Client application] --> DP[Data plane - Go]
    CP --> DB[(PostgreSQL)]
    CP -. versioned configuration snapshots .-> DP
    DP --> P[Approved LLM providers]
    DP -. advanced detectors - later .-> ML[Python security service]
    DP -. shared quotas - later .-> Redis[(Redis)]
    DP -. durable events - later .-> Events[Kafka if justified]
```

See [HLD](docs/architecture/HLD.md) for service boundaries, request lifecycle and design trade-offs.

## Documentation

| Document | Purpose |
|---|---|
| [Product requirements (PRD)](docs/PRD.md) | Product overview, users, complete feature catalogue and use cases |
| [Technical requirements](docs/requirements.md) | Functional/non-functional requirements and release acceptance gates |
| [Roadmap](ROADMAP.md) | Planned releases and exit criteria |
| [High-level design](docs/architecture/HLD.md) | System architecture and component communication |
| [Low-level design](docs/architecture/LLD.md) | Initial package structure and interface design |
| [Architecture decisions](docs/decisions/index.md) | Reasons, alternatives and trade-offs |
| [API contract](docs/api/contract.md) | Draft endpoints, formats and error semantics |
| [Threat model](docs/threat-model.md) | Risks, mitigations and residual limitations |
| [Testing strategy](docs/testing-strategy.md) | Unit, integration, security and performance checks |
| [Implementation status](PROGRESS.md) | Verified progress and next work item |

## Getting started

The gateway is at the design stage. The [first implementation task](docs/tasks/001-bootstrap.md) establishes a Go HTTP service and deterministic handler tests. Go, Git and an editor are sufficient for that increment; external providers and infrastructure are not required yet.

Once source code and the Go module exist, run the documented verification commands from the module root:

```sh
go fmt ./...
go vet ./...
go test ./...
go test -race ./...
```

No test, benchmark or deployment results are currently claimed.

## Security and project boundaries

Use synthetic data for development and testing. Do not send real confidential information, patient records, customer data or credentials to a public demo. The gateway cannot protect bypass traffic or guarantee prevention of all attacks. Buffered streaming has different security properties from strict full-response inspection; credentials must never be persisted or exposed through telemetry.

See [Security](SECURITY.md) and [Contributing](CONTRIBUTING.md). A project license has not yet been selected; public visibility does not automatically grant reuse rights.
