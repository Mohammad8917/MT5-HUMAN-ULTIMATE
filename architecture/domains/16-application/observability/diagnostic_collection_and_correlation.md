# Diagnostic Collection and Correlation

- **Specification ID:** APP-OBS-DIAG-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate collection of already-approved diagnostic events and their correlation into one operation/incident timeline. It does not create low-level logs, metrics or traces.

## Correlation contract
Use stable incident, operation, trace and span identifiers from published contracts. Preserve source component, event schema version, timestamp semantic, causal parent and provenance. Do not fabricate causal ordering from wall-clock timestamps alone.

## Collection rules
Select diagnostics by explicit incident scope and bounded time/volume; validate schema and producer identity; redact sensitive fields before aggregation; retain source references and integrity metadata; distinguish missing, delayed, duplicate and malformed events. Deduplication must not erase distinct event identity.

## Privacy and lifecycle
No raw screenshot/OCR or credentials by default. Collection is least-privilege, bounded, cancellable and auditable. Export requires separate authorization. Retention follows approved policy.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-ENG-001, diagnostic event, trace context and structured log contracts from 03-contracts.

## Mandatory boundaries
Application coordinates published contracts only; resource owners retain implementation and cleanup. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001 and CAP-VAL-001 where applicable.
- **Contracts:** CT-ENG-001, CTR-015 (diagnostic event), CTR-018 (structured log event), CTR-019 (telemetry record), CTR-020 (trace context), and CT-DATA-001 for artifact references.

## Required verification
State-machine and contract tests; concurrent start/stop; cancellation, timeout, crash and restart injection; resource leak checks; redaction/privacy; adapter integration.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible test outputs, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.