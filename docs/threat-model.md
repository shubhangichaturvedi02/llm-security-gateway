# Threat model — baseline

Assets: provider credentials, gateway keys, tenant configuration and audit metadata, raw prompts/responses in transit, service availability. Trust boundaries: client → gateway; admin → control plane; gateway → provider; config transport/store; telemetry pipeline; optional detector service. Assume an untrusted caller, malicious tenant, compromised client, buggy provider or failed dependency. The gateway itself is a trusted component requiring protection.

| Threat | Baseline control | Validation |
|---|---|---|
| Tenant spoofing or cross-tenant reads | Server-derived identity; tenant scope across query/cache/audit | Two-tenant access tests |
| Credential exposure | Transient BYOK; one-way app-key verifier; TLS; header allowlist; no raw logging | Secret canary in test requests and errors |
| SSRF/key forwarding | Fixed approved HTTPS providers; prevent arbitrary URLs and unsafe redirects | Redirect/host tests with synthetic key |
| Prompt injection/data leakage | Configurable detector signals and enforcement; least-privilege external tools; no confidential data in prompts | Synthetic benign/adversarial evaluation; disclose misses |
| Policy bypass/misconfiguration | Mandatory precedence, compatibility validation, immutable snapshots | Conflict/mode and stale policy tests |
| Stale policies or revoked keys | Reconciliation and hard expiry; fail-closed when unverifiable | Missed update, expiry, cold start tests |
| Oversized/slow requests or streams | Body/read/stream deadlines and bounded queues/buffers | Malformed/oversized/cancel/overload tests |
| Noisy neighbour | Tenant quotas and fair scheduling | Parallel multi-tenant saturation test |
| Sensitive telemetry | Redacted structured audit events; retention/access controls | Search captured logs for synthetic canaries |
| Dependency compromise or unsafe update | Minimal dependencies, pinned module sums, CI vulnerability checks in future, review supply chain | Dependency review and vulnerability scan |
| Audit outage | Define durability requirements and failure policy before production | Inject sink failure and verify stated guarantees |
| Partial output leakage | Strict mode for complete-context rules; bounded buffering only with compatible detectors | Split-boundary tests, midstream block |

Residual risks: false negatives and positives, semantic attacks outside detector coverage, malicious or compromised provider, already-emitted stream data, bypass traffic, configuration propagation window, sensitive content in process memory, denial of service and incomplete controls. Gateway key and provider key are distinct; never print either. Synthetic-only local demo; no compliance claims.
