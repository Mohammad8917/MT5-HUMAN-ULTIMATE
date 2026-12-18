# Authorization Expiry Rules

**Specification ID:** INT-AUTH-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define invalidation conditions and expiry semantics for a human-approved visual action authorization.

## Non-responsibilities
Does not choose the policy lifetime or risk classification; 14-safety and the approved product policy own those decisions. Does not refresh approval automatically.

## Owner / consumers
Owner: 05-interaction for enforcing expiry during execution. Consumer: 14-safety for issuing scoped decisions; 04-platform/07-terminal/08-chart supply current target and viewport state.

## Inputs / outputs
Inputs: issued-at time, expiry/deadline, action fingerprint, target/process/window generation, chart identity and viewport generation, approval reference, policy version. Output: VALID or an explicit invalidation reason.

## Expiry and invalidation
Authorization is invalid when its deadline is reached; target identity or generation changes; window/session changes; chart symbol/timeframe/viewport changes in a way that affects action meaning or coordinates; action parameters differ; safety policy version changes; required evidence becomes stale; user cancels; or a material precondition is no longer true. The policy must define per-action freshness windows; this specification does not invent numeric durations.

## Contract
Use monotonic deadlines for in-process expiry and timezone-aware UTC timestamps for audit. Approval tokens are single-use and bound to an immutable action fingerprint. No automatic renewal, replay or widening of scope.

## Errors / uncertainty
Missing clock, inconsistent timestamps, unknown generation or unverifiable fingerprint means INVALID/UNKNOWN and blocks dispatch.

## Security / privacy
Tokens must be unguessable within the application boundary and protected from logs. Approval metadata must not contain credentials or full screenshot content.

## State / concurrency
Expiry checks are atomic with final pre-dispatch validation. Concurrent dispatch attempts against one token must allow at most one consumer.

## Lifecycle
Token is consumed on dispatch attempt according to policy; a timeout after dispatch does not restore it. A new approval requires a new proposal and explicit human confirmation.

## Traceability
Constitution §§1–2, 5–10, 22–24, 26–30, 40–41. CAP-INT-001 primary; CAP-INT-002 for outcome reconciliation; CAP-OPS-001 for deadline/cancellation.

## Tests
Expiry boundary; clock jumps vs monotonic deadline; token replay; concurrent consumption; target PID/HWND generation change; symbol/timeframe/viewport change; action parameter mutation; policy version change; user cancellation; stale evidence.

## Acceptance
Approved expiry values and invalidation matrix must be recorded by 14-safety/owner; all boundary/race tests pass. Current result OPEN / NOT PROVEN.

## Benchmark rubric
Compare time/validation contracts with Pydantic, runtime semantics with CPython and race testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
