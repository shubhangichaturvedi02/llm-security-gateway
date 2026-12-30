# Product Requirements Document — LLM Security Gateway

**Product status:** Design baseline; all capabilities below are planned unless explicitly marked otherwise. No application functionality has been implemented or validated yet.

## 1. Product overview

LLM Security Gateway is a centralized API layer that sits between an organization's applications and approved large language model providers. It provides consistent access control, configurable security inspection, tenant-level governance, usage controls and visibility into LLM traffic without requiring every application to implement those controls independently.

The gateway routes and inspects requests and responses; it does not host or train models.

```mermaid
flowchart LR
    A[Customer chatbot] --> G[LLM Security Gateway]
    B[Internal AI assistant] --> G
    C[Document application] --> G
    Admin[Organisation administrator] -. configures policies .-> G
    G --> P[Approved external LLM provider]
    G --> M[Other approved provider adapters]
    G -. redacted events .-> O[Security and operations]
```

This is the intended product behavior, not the deployed architecture.

## 2. Why the product exists

| Problem | Product capability | Expected benefit |
|---|---|---|
| Each application integrates with a different LLM API | Unified API and provider adapters | Consistent integration for the supported API subset |
| Applications may transmit unnecessary personal information or secrets | Configurable input inspection and masking/blocking | Reduce avoidable exposure |
| Untrusted inputs can attempt to override instructions | Prompt-injection risk detection and policy enforcement | Identify and respond to detectable risk patterns |
| Generated responses can expose sensitive information | Independently configured output inspection | Apply controls before content is delivered, within inspection-mode limits |
| Different applications need different controls | Tenant-wide mandatory policies plus application-specific rules | Central governance without a single inflexible policy |
| Runaway traffic may exhaust limits or increase provider costs | Application and tenant quotas, rate limits and resource controls | Bound permitted usage and protect shared capacity |
| Security and usage data is scattered | Tenant-scoped, redacted audit events and usage metadata | Improve visibility without retaining unnecessary sensitive text |

The gateway can only control LLM traffic routed through it. It does not guarantee that all attacks, personal information or harmful outputs will be identified.

## 3. Target users

| User | Needs |
|---|---|
| Application developer | Integrate with a single API; choose approved providers and models; receive consistent responses and safe errors |
| Organisation administrator | Register applications, assign permissions, configure mandatory and app-specific policies and quotas, manage gateway credentials |
| Security engineer | Define security controls and review detections, failures and policy outcomes without exposing sensitive content |
| Platform operator | Monitor errors, latency, throughput, provider health, queue saturation and resource utilization |

The product targets organization-owned, trusted backend applications. Browser applications must not embed or expose private provider credentials. A graphical dashboard is a future enhancement; initial product administration and audit access can be API-based.

## 4. Feature catalogue

All feature groups are planned. The milestone column indicates earliest meaningful delivery; full behavior may require subsequent releases. See the [roadmap](../ROADMAP.md) and [functional requirements](requirements.md) for detailed gates.

| ID | Product capability | What it does | Milestone |
|---|---|---|---|
| CAP-01 | Unified LLM API | Common text-chat request and response contract; adapter handles supported provider-specific differences; mock first, at least one real provider in full MVP | v0.1, v0.3 |
| CAP-02 | Tenant and application management | Model multiple organizations and apps; enforce authenticated tenant ownership; later register/manage them through a control plane | v0.2, v0.4 |
| CAP-03 | Authentication and provider credentials | Authenticate applications with gateway keys; let trusted clients supply provider credentials transiently; support approved provider/model grants and managed key lifecycle | v0.2–v0.4 |
| CAP-04 | Hierarchical security policies | Configure tenant mandatory rules and application-specific rules; validate and resolve effective policies without weakening required protections | v0.2, v0.4 |
| CAP-05 | Request security inspection | Detect supported sensitive-data patterns and prompt-risk signals; evaluate applicable detectors within bounds; aggregate findings and enforce configured actions | v0.2 |
| CAP-06 | Response security inspection | Apply independently configurable rules to non-streaming output before release; block, mask, flag or allow compatible findings | v0.2 |
| CAP-07 | Streaming and inspection modes | Support passthrough, bounded buffered streaming and strict full-response inspection, with compatibility checks, stream cancellation and bounded buffers | v0.5 |
| CAP-08 | Configurable failure handling | Distinguish successful checks from detection failures; use detector-specific timeouts and policy-governed failure behavior; required checks cannot silently fail open | v0.2, v0.4 |
| CAP-09 | Rate limits and quotas | Enforce per-app and per-tenant quotas; shared enforcement across replicas in distributed release | v0.3, v0.6 |
| CAP-10 | Resource isolation and fair scheduling | Bound concurrency, queue size and deadlines; share capacity fairly among tenants; shed excess load safely | v0.6 |
| CAP-11 | Policy distribution and freshness | Separate control and data plane deployments; update versioned local policies, reconcile missed updates, and reject requests when required configuration expires | v0.4 |
| CAP-12 | Security audit and usage visibility | Tenant-scoped redacted events, outcomes, detector failures, policy versions, latency and token counts when available; durable processing and operational metrics later | v0.2, v0.7–v0.8 |

### Future enhancements (not required for full MVP)

- Advanced ML-based detection and security evaluation.
- Automatic provider fallback, model routing beyond the initial supported selection, and monetary budget accounting.
- Administrative dashboard, comparative evaluation of external guardrails, and additional provider adapters.
- Advanced deployment orchestration, scaling and operational optimization.

Kafka is a candidate for durable event processing when replay and independent consumers justify it, not a customer-facing feature or mandatory technology choice. A specific real provider will be selected and tested during implementation; the product does not currently claim support for any commercial provider.

## 5. How the product behaves

### 5.1 An application calls an LLM

1. A registered application authenticates to the gateway and requests an approved provider/model.
2. The gateway resolves the application's tenant, effective security policy and applicable usage limits.
3. Supported detectors inspect the original request and report findings or failures.
4. The gateway evaluates its policy: block the request, forward it unchanged, mask protected content or record a flag.
5. If permitted, it calls the selected provider with its approved request and transient provider credential when required.
6. It inspects the response according to the configured output policy and returns approved content or a sanitized error.
7. It records tenant-scoped, redacted outcome metadata.

The provider is not called for blocked input. A response block prevents delivery of protected content in full-response mode; streaming has specific limits described below.

### 5.2 Policy actions

The detector reports a finding; the effective policy chooses the applicable action.

| Action | Intended behavior | Example |
|---|---|---|
| ALLOW | Forward content if no other policy blocks it | An ordinary supported request |
| BLOCK | Reject or terminate the request/response as appropriate | A mandatory secret-leakage rule matches |
| MASK | Replace supported sensitive spans before forwarding/releasing | `[EMAIL]` instead of a fictional email address |
| FLAG | Permit content only if no other constraint blocks it; record a redacted risk event | A non-blocking prompt-risk signal |

Only detector-supported action types may be configured. Evaluate applicable detectors against original content before transforming; BLOCK takes precedence when findings conflict. MASK and FLAG may coexist when allowed. No raw matched value belongs in audit records.

**Illustrative policy example:** an organization requires that detectable credentials be blocked. A document app masks email addresses; an internal assistant flags permitted email matches. Neither may override the organization's mandatory credential rule. Exact detector capabilities will be established through implementation and tests.

### 5.3 Handling a detector failure

A detector's result is one of PASS (completed, no finding), VIOLATION (finding present), or ERROR (not evaluated successfully). A tenant can configure a compatible failure policy within organization-level constraints. A required check defaults to rejection when its evaluation fails; an explicit permitted fail-open action records the failure. No failure is mislabeled as a successful security pass.

### 5.4 Streaming response choices

| Mode | Client experience | Security implication |
|---|---|---|
| PASSTHROUGH | Immediate provider stream | Available only when effective output policy permits bypassing inspection |
| BUFFERED | Streaming after limited inspection delay | Available for detectors explicitly supporting bounded incremental inspection; may miss context-dependent risks |
| STRICT | Content released after complete bounded response is inspected | Not real-time token streaming; increased delay; oversized responses rejected |

For instance, receiving a fictional email in multiple chunks requires enough lookahead to identify the complete pattern. Once tokens have been sent, they cannot be retracted. Incompatible inspection modes must be rejected rather than quietly weakening mandatory policies.

### 5.5 Administration and policy updates

An authorized administrator configures organization and application rules. Gateways process requests with a validated, versioned policy snapshot. Configuration updates are reconciled across instances; valid snapshots allow temporary control-plane outages. An expired required configuration blocks new processing if it cannot be refreshed. The full design must define bounded revocation freshness and treatment of long-running streams.

### 5.6 Shared capacity and usage

An organization's chatbot might have a lower request limit than its internal assistant, while both share a tenant-wide limit. If a detector is saturated, tasks may wait in a bounded queue. Queue waiting counts toward deadlines; full or expired work is rejected. Per-tenant quotas and fair dispatch protect other tenants from a noisy neighbor. Limits reduce usage risk but do not guarantee monetary cost control; token/spending budgets are later work.

## 6. Representative use cases

All examples are synthetic and describe intended behavior.

| Use case | Example | Expected result |
|---|---|---|
| Sensitive input | A user includes a fictional email address alongside a legitimate question | Email is masked when the app policy requires masking; approved content is forwarded |
| Prompt-risk signal | A user asks the model to ignore its configured task and disclose confidential instructions | Matching detector generates a finding; policy may block or flag; undetected attacks remain possible |
| Multiple findings | A prompt contains an email and a risk signal; policy says MASK and BLOCK respectively | Both applicable findings can be recorded safely; BLOCK wins; no upstream call |
| Sensitive output | A fictional provider response contains an identifier prohibited by the app policy | Full-response mode blocks or masks before releasing; buffered mode is permitted only for compatible rules |
| Tenant isolation | App A attempts to access tenant B's policy | Denied; tenant identity comes from authentication |
| Quota/overload | Tenant A exceeds its allowed queue or request rate | Excess work is rejected or queued within limits; other tenants retain their permitted capacity |
| Control-plane outage | A gateway has a currently valid policy snapshot, but configuration service is unreachable | Continue only within validity constraints; reject if required configuration expires |
| Client disconnect | A client closes an active stream | Cancel upstream work and release resources where supported |

## 7. Release scope and success criteria

| Delivery | Product scope | Evidence required |
|---|---|---|
| Offline vertical slice (v0.1–v0.2) | Mock provider, common API, configured tenant/app identity, basic policy engine, non-streaming checks and redacted events | Deterministic integration; invalid credentials/tenant spoofing rejected; masking and blocking tests; no upstream call on blocked input; bounded failure behavior |
| Full MVP (v0.3–v1.0 roadmap) | Real provider integration, managed tenant/auth/policy lifecycle, independent planes, versioned config, configurable streaming, shared limits, durable audit and operational visibility | Verified tenant isolation, credential exclusion, expiry and cancellation, streaming tests, resource controls, deployment and measured performance/security evaluation |
| Later | Advanced detectors, budgets/fallback, additional integrations, dashboard and operation at larger scale | Separate requirements and evidence |

Proposed initial engineering targets: 10 tenants, 50 applications, 100 requests/s, 500 open streams, p95 basic inspection overhead <=100 ms. These are unverified design assumptions; actual benchmark methodology and results must be reported. Availability is an aspiration, not an SLA. The detailed technical release gates and NFRs appear in [requirements.md](requirements.md).

## 8. Explicit product boundaries

- Not a chatbot, model host, training system, RAG platform, vector database or autonomous agent.
- Not a complete data-loss prevention system, guaranteed prompt-injection defense, medical compliance solution, or production certification.
- No exact compatibility promise for any provider API until supported fields and behaviors have been tested.
- No persistent provider credentials; raw content and secrets must not be exposed through telemetry or audit events.
- No mandatory dashboard, Python service, Kafka broker or Kubernetes deployment merely for product scope.

## 9. Traceability to technical specification

Product capabilities are grouped here for readers; the canonical technical requirements are in [requirements.md](requirements.md).

| Capability | Relevant requirements |
|---|---|
| CAP-01 | FR-040–041, FR-047 |
| CAP-02 | FR-001, FR-035–037 |
| CAP-03 | FR-019–023, FR-046–047 |
| CAP-04 | FR-002–009, FR-013 |
| CAP-05 | FR-006–014, FR-024, FR-043 |
| CAP-06 | FR-025–026, FR-034 |
| CAP-07 | FR-027–034 |
| CAP-08 | FR-015–018, NFR-006, NFR-011 |
| CAP-09 | FR-038, NFR-002, NFR-004 |
| CAP-10 | NFR-008–014 |
| CAP-11 | FR-042, FR-044, FR-046, NFR-006 |
| CAP-12 | FR-014, FR-018, FR-039, FR-045, NFR-007 |
| Later | FR-048 |

## 10. Reading order

1. [README](../README.md) — concise project entry point.
2. This PRD — product capabilities, user journeys and boundaries.
3. [Technical requirements](requirements.md) — detailed functional/non-functional requirements and acceptance gates.
4. [Roadmap](../ROADMAP.md) — releases and exit criteria.
5. [High-level design](architecture/HLD.md) and [low-level design](architecture/LLD.md) — technical architecture and incremental implementation.
6. [Architecture decisions](decisions/index.md), [threat model](threat-model.md), [testing strategy](testing-strategy.md) — rationale, risks and verification.
7. [Implementation status](../PROGRESS.md) — actual progress, separate from planned scope.
