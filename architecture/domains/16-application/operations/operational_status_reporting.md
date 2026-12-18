# Operational Status Reporting

- **Specification ID:** APP-OPS-STATUS-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define a consistent, non-sensitive status report of application operation, component readiness, capability availability and unresolved blockers.

## Report contract
Include report ID, runtime/build/config fingerprint, generation time and freshness, lifecycle state, per-component status, capability availability disposition, active/unknown operation counts, dependency health, last successful observation timestamp where relevant, and classified blockers. Do not equate process liveness with capability readiness or acceptance PASS.

## Rules
Only use typed health/lifecycle contracts; stale/missing data is marked UNKNOWN. Keep availability, runtime health and acceptance verdict as separate vocabularies. Reports are read-only and cannot mutate state or authorize action. User-facing summaries must not reveal secrets, raw screenshots, OCR content or sensitive paths.

## Failure behavior
Partial report is explicitly PARTIAL with missing components; no optimistic aggregate. Correlation IDs allow diagnosis without payload disclosure. Reporting must be bounded and not delay shutdown.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CT-ENG-001 and health/status/acceptance verdict contracts.

## Mandatory boundaries
Application coordinates published contracts only; resource owners retain implementation and cleanup. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001 and CAP-VAL-001 where applicable.
- **Contracts:** CT-ENG-001, CTR-016 (health status), CTR-023 (acceptance verdict vocabulary) and CT-DATA-001 for persisted status evidence where applicable.

## Required verification
State-machine and contract tests; concurrent start/stop; cancellation, timeout, crash and restart injection; resource leak checks; redaction/privacy; adapter integration.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible test outputs, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.