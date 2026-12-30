# ADR-006 — Versioned local configuration and expiry
Status: hard expiry agreed; transport proposed.

Context: control plane may fail; update signals can be missed, duplicated or reordered.

Alternatives: synchronous lookups; events only; versioned snapshots with reconciliation and bounded validity.

Decision: valid immutable snapshots on data plane; never use unverified expired policy. Bootstrap/reconcile periodically using authenticated transport and monotonic versions, atomic replacement. Notifications are optional hints; initially use polling, then evaluate Redis Pub/Sub to reduce invalidation latency. Kafka broadcasts to every local cache only with distinct consumer-group/offset design; no need for Kafka solely for this.

Consequences: bounded staleness, not immediate consistency. Define revocation window and behaviour for existing long streams. If control unavailable and snapshot expires, reject. Durable DB event publication may need transactional outbox.
