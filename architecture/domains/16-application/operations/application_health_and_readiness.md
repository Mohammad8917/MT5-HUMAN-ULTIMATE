# Application Health and Readiness

- **Specification ID:** APP-OPS-HEALTH-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the aggregated application health/readiness report from health signals supplied by resource-owning components. It does not probe or repair those components directly.

## Health dimensions
Report process liveness, initialization state, dependency readiness, capability availability disposition, degraded mode, storage readiness, observation readiness, safety-policy readiness and shutdown state separately. A healthy process is not proof of a ready capability or accepted product behavior. Readiness is scoped to a declared operation/capability and includes the evidence timestamp and source component.

## Inputs and output
Inputs are typed, versioned health snapshots with component identity, status, observed-at time, dependency references, reason codes and freshness. Output is immutable aggregate with per-component state, stale/missing signal flags, capability readiness and overall disposition. Missing/stale signals yield UNKNOWN/NOT READY, never optimistic READY.

## Ownership and failure
Each component owns its health assertions; application aggregates only. Conflicting signals remain visible. Health collection is bounded and must not block critical shutdown. No automatic remediation or retry is implied by a health report.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CT-ENG-001 and approved health-status contract from 03-contracts.

## Mandatory boundaries
Application coordinates published contracts only; it does not own platform, domain, safety, persistence or presentation internals. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. buy/sell/close/modify/new_order/one_click and aliases remain forbidden. Unknown state fails closed. Requests, deadlines, cancellation, correlation, resource ownership and cleanup are explicit. No global mutable state or GIL-based safety assumption. Sensitive screenshots/OCR/window data are minimized and redacted.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product/capability), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 where applicable; named capability IDs below are grounded in the acceptance matrix.
- **Contracts:** CT-ENG-001 and approved health/diagnostic/lifecycle contracts from 03-contracts. No unapproved contract ID is invented.

## Required verification
State/contract tests, failure injection, timeout/cancellation/shutdown, redaction/privacy, bounded resource behavior, architecture boundary checks, and real target-adapter tests for runtime claims.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible commands/results, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove installed target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest, OpenTelemetry Python and uv; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.