# ADR-004 — Application-supplied provider credentials
Status: agreed direction.

Context: user selected application-managed credentials to avoid persistent provider-key storage.

Alternatives: gateway-managed secrets; BYOK; hybrid.

Decision: BYOK for supported real providers; independent app authentication. Transient provider credentials, no persistent storage, no logs/traces/errors containing them. Use fixed provider destinations, safe headers, TLS and no unsafe redirects. Mock provider requires no credential.

Consequences: lower persistent provider secret burden, but clients still rotate keys and gateway must safely handle them in memory. Billing remains with provider account; per-app request attribution does not imply control over provider billing.
