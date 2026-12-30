# ADR-005 — Response inspection and streaming
Status: agreed direction; implementation deferred until full MVP milestone.

Context: clients require both streaming and independently configurable request/response policies.

Alternatives: input-only; complete output only; configurable passthrough, buffered and strict.

Decision: PASSTHROUGH when no mandatory inspection; BUFFERED only with detector-supported finite lookahead and bounded retention; STRICT full bounded response before delivery. Fail invalid configurations, terminate blocked streams, cancel upstream. Do not imply released data can be retracted.

Consequences: buffering delays TTFT; strict is not real-time streaming; arbitrary semantic detection requires full context and may still be inaccurate. Need SSE state-machine LLD and adversarial boundary tests before implementation.
