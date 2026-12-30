# LLM Security Gateway

A learning-oriented, security-first gateway for applications that call large language models. The goal is to provide a common API, centralised security policies, provider adapters and observable, tenant-aware request processing.

**Status:** Design baseline. No application functionality is implemented yet. This is not production-ready security software.

## Problem

Applications often duplicate LLM provider integration, credential handling, security checks, quotas and logging. A gateway can apply consistent controls to traffic that is explicitly routed through it. It cannot protect traffic that bypasses it or guarantee detection of every attack.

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
    DP -. durable events - later .-> Events[Kafka]
```

The first delivery is deliberately smaller than this target architecture. See the [roadmap](ROADMAP.md) and [HLD](docs/architecture/HLD.md).

## Documentation

- [Requirements and release scope](docs/requirements.md)
- [High-level design](docs/architecture/HLD.md)
- [Low-level design: first vertical slice](docs/architecture/LLD.md)
- [API draft](docs/api/contract.md)
- [Threat model](docs/threat-model.md)
- [Testing strategy](docs/testing-strategy.md)
- [Architecture decision records](docs/decisions/index.md)
- [Roadmap](ROADMAP.md)
- [Current progress](PROGRESS.md)
- [First implementation task](docs/tasks/001-bootstrap.md)
- [Contributing](CONTRIBUTING.md) and [Security](SECURITY.md)

## Getting started

The project is currently at the design stage. Prerequisites for the first implementation task: Go, Git and an editor. Docker, external LLM credentials, Redis and Kafka are not required for the first task. Once the Go module exists, the first verification commands will be:

```sh
go fmt ./...
go vet ./...
go test ./...
go test -race ./...
```

Do not run these commands until the module has been initialized.

## Security and limitations

Use only synthetic data and test credentials. Do not send real health information, customer data, proprietary code or credentials to a public demo. BYOK credentials are intended to be handled transiently by the gateway; future implementation must prevent their persistence and accidental disclosure.

Prompt and PII detection are imperfect. Buffered streaming cannot provide the same assurance as full-response inspection. Publish actual evaluation and benchmark results, including failures, rather than claiming comprehensive protection.

No open-source license has been selected yet; a public repository does not automatically grant reuse rights. Choose a license before inviting external contributions.
