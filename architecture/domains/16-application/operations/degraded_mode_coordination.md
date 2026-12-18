# Degraded Mode Coordination

- **Specification ID:** APP-OPS-DEGRADED-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate explicit reduced-capability operation when one or more dependencies are unavailable or unhealthy. It does not decide the domain's analytical correctness or invent substitute capability.

## Degraded mode model
A degraded profile declares unavailable capability IDs, permitted remaining operations, blocked dependent workflows, user-visible reason, start time, evidence source and exit criteria. No implicit fallback. UNKNOWN dependency status is treated as unavailable for dependent work. Mandatory safety/identity/freshness gates cannot be degraded away.

## Rules
Compute dependency closure from approved capability contracts; block workflows requiring missing capabilities; preserve unaffected independent capabilities only when their contracts prove isolation; publish immutable status; re-evaluate on fresh health signals; exit degraded mode only after explicit readiness evidence. No external market data or alternate API fallback.

## Safety and recovery
If safety, authorization, target identity, evidence integrity or post-action verification is unavailable, state-changing interaction is disabled. Prohibited order actions remain denied. Recovery is coordinated through the recovery workflow and never replays uncertain UI actions.

## CAP and contract traceability
CAP-OPS-001, CAP-INT-001, CAP-INT-002, CAP-VAL-001; CT-ENG-001 and capability/health status contracts.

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