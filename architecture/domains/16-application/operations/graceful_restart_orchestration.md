# Graceful Restart Orchestration

- **Specification ID:** APP-OPS-RESTART-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate a controlled application restart after the current runtime reaches a safe stopped/recoverable state. It does not restart MT5 or force-terminate external processes.

## Preconditions
Restart request is authorized by application policy; no unresolved sensitive action is assumed complete; active operations are drained or classified UNKNOWN; required recovery checkpoint and diagnostic references are durable; restart budget/deadline is bounded.

## Sequence
Stop new admission; execute deterministic shutdown; verify component cleanup reports; persist restart intent and checkpoint; validate configuration/schema/dependency compatibility; invoke composition-root startup; run readiness checks; execute recovery workflow for pending operations; publish READY only after required gates pass. Otherwise remain DEGRADED/FAILED and report blockers.

## Prohibitions
Never replay a potentially executed UI action; never auto-focus or change MT5 state as part of restart; never clear unknown/user-owned drawings; no order actions. Restart does not erase audit or retention records.

## Failure and concurrency
Restart is serialized and idempotent by restart ID. A second request joins/reports the active restart rather than creating duplicate startup. Crash during restart is recovered from durable intent and classified component states.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-ENG-001, CT-DATA-001 and lifecycle/recovery contracts.

## Mandatory boundaries
Application coordinates published contracts only; resource owners retain implementation and cleanup. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001 and CAP-VAL-001 where applicable.
- **Contracts:** CT-ENG-001, CT-DATA-001 and approved lifecycle/diagnostic contracts in 03-contracts.

## Required verification
State-machine and contract tests; concurrent start/stop; cancellation, timeout, crash and restart injection; resource leak checks; redaction/privacy; adapter integration.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible test outputs, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.