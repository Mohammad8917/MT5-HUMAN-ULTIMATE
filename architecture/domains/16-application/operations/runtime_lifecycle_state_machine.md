# Runtime Lifecycle State Machine

- **Specification ID:** APP-OPS-LIFECYCLE-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the application runtime's externally observable lifecycle states and legal transitions, coordinating component-owned startup and shutdown.

## State model
UNINITIALIZED → INITIALIZING → READY; READY may transition to DEGRADED or STOPPING; DEGRADED may recover to READY or move to STOPPING; STOPPING → STOPPED. Any active state may transition to FAILED under defined fatal conditions. FAILED is not READY; restart requires explicit recovery workflow. State changes include monotonic transition sequence, UTC audit timestamp, cause, component readiness snapshot and correlation ID.

## Transition guards
READY requires all mandatory dependencies initialized and safety gates available. DEGRADED must declare blocked capabilities. STOPPING rejects new work. STOPPED requires cleanup completion or explicit unresolved-resource report. UNKNOWN health never permits READY. Illegal or stale transitions are rejected.

## Ownership and concurrency
Application owns aggregate lifecycle; each component owns its internal state. Serialize transitions per runtime instance; readers receive immutable snapshots. No process-global mutable singleton state. Composition root owns dependency-ordered startup/shutdown.

## Failure behavior
Initialization failure triggers bounded cleanup of already-started components and preserves the original error. Cleanup failure is separately reported. Restart is never automatic unless a separately approved policy exists; pending UI actions remain UNKNOWN and require recovery review.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CT-ENG-001 and lifecycle/health contracts.

## Mandatory boundaries
Application coordinates published contracts only; resource owners retain implementation and cleanup. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001 and CAP-VAL-001 where applicable.
- **Contracts:** CT-ENG-001, CTR-016 (health status), CTR-032 (resource lifecycle), CTR-033 (runtime readiness) and CTR-034 (shutdown signal).

## Required verification
State-machine and contract tests; concurrent start/stop; cancellation, timeout, crash and restart injection; resource leak checks; redaction/privacy; adapter integration.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible test outputs, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.