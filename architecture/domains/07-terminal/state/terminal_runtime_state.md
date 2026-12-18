# Terminal Runtime State

**Specification ID:** TERM-STATE-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Represent the latest evidence-backed runtime condition of one terminal generation, combining lifecycle, process/window availability and build identity without collapsing distinct facts into a single connected flag.

## Non-responsibilities
Does not decide operation readiness, broker authentication, chart validity, interaction authorization or trading permission.

## Owner and dependencies
Owner: 07-terminal. Consumers: terminal snapshot, readiness evaluation, 06-observation and 16-application. Depends on terminal lifecycle, process/window identity, generation and build metadata. Allowed public contracts: 03-contracts and 04-platform adapter results. Forbidden: direct OS APIs, broker APIs, MT5 Python API, MQL5 bridge, database access and presentation-layer state.

## Runtime state contract
RuntimeState includes terminal instance/generation, process status, window status, lifecycle status, build metadata reference, last observed time, freshness, source evidence, adapter health, per-dimension status and aggregate disposition: AVAILABLE, DEGRADED, UNAVAILABLE or UNKNOWN.

The aggregate is a summary only; consumers must inspect individual dimensions and their reason codes.

## Rules
- Process existence does not imply a usable window.
- Window existence does not imply correct terminal identity.
- Correct identity does not imply broker connection or operation readiness.
- A stale state cannot be presented as current.
- Contradictory sources produce UNKNOWN/DEGRADED, not optimistic aggregation.
- Process/window generation mismatch makes the state UNAVAILABLE for current use.
- Runtime state never authorizes UI input or order actions.

## Errors and uncertainty
Adapter failure, partial enumeration, stale metadata, unsupported build, window loss, process exit and source conflict remain distinguishable. Missing dimensions are UNKNOWN, not false or true by default.

## State and concurrency
State is immutable and generation-scoped. Updates are ordered by source sequence and monotonic observation time. Out-of-order observations cannot overwrite newer state. No shared mutable global runtime object.

## Security and privacy
Exclude account IDs and credentials. Avoid exposing full executable paths. Treat all platform metadata as untrusted until validated.

## Traceability
CAP-OBS-001, CAP-OBS-002, CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section runtime/lifecycle requirements to be mapped centrally.

## Tests and acceptance
Test combinations of process/window states, stale and conflicting sources, generation changes, out-of-order events, adapter loss, partial enumeration and serialization. Target Windows/MT5 evidence required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare immutable state and time handling with CPython, model validation with Pydantic and contract testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.