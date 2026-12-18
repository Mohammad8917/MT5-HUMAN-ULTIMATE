# Terminal Generation Identity

**Specification ID:** TERM-ID-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the generation token that separates one continuous terminal runtime instance from a restarted, replaced or otherwise discontinuous instance.

## Non-responsibilities
Does not identify the broker, inspect market data, decide whether the terminal is ready, perform capture or authorize actions.

## Owner and consumers
Owner: 07-terminal. Consumers: terminal snapshot, window/process identity, lifecycle, 06-observation freshness/provenance, 08-chart and 16-application. Depends on verified process and window identity references from 04-platform/07-terminal and public contracts from 03-contracts.

## Contract
TerminalGenerationIdentity contains terminal instance ID, generation ID, generation sequence, creation/first-observed time, process identity reference, window identity reference, continuity evidence, invalidation reason, policy version and status: CURRENT, INVALIDATED or UNKNOWN.

A generation is created only after required identity evidence is available. It is invalidated on process exit/restart, PID reuse, executable replacement, loss of required window binding, ambiguous candidate resolution or any continuity gap that cannot be proven safe.

## Invariants
- Generation IDs are unique and never reused.
- Generation sequence is strictly increasing within a terminal instance.
- No observation, cached state or coordinate mapping from an invalidated generation may be treated as current.
- Uncertainty about continuity invalidates current-use eligibility; do not assume continuity.
- A new generation does not inherit broker connection, readiness or chart state from the previous generation.
- Generation identity is not a security credential and cannot be caller-forged.

## Errors and uncertainty
Missing process/window evidence, conflicting identities, clock anomaly, generation-store collision and restart race yield UNKNOWN/INVALIDATED with reason. A missing invalidation event must be treated conservatively when later evidence reveals discontinuity.

## Security and privacy
Use opaque IDs without embedding usernames, account numbers or filesystem paths. Protect generation creation/invalidation events from tampering through the approved audit boundary.

## State and concurrency
Generation allocation must be atomic. Concurrent observers for the same process instance converge on one generation only when continuity evidence is identical; otherwise mark conflict and require re-resolution. Consumers receive immutable references.

## Traceability
CAP-OBS-001 primary; CAP-OBS-002 freshness/provenance; CAP-CHART-002 coordinate invalidation; CAP-OPS-001; CAP-VAL-001. Contract CT-WIN-001 and CT-ENG-001. Related requirement: target identity and evidence freshness/audit in the normative 41-section set; exact IDs to be resolved centrally.

## Tests and acceptance
Test start/restart, PID/HWND reuse, process exit between checks, executable replacement, window loss/reacquisition, concurrent allocation, old-cache rejection and generation collision. End-to-end Windows/MT5 evidence required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare monotonic identity/state handling with CPython, immutable contract patterns with Pydantic and event correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.