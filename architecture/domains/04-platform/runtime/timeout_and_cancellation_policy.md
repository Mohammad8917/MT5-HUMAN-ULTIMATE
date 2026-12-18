# Timeout and Cancellation Policy

**Specification ID:** PLAT-RUNTIME-012  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define consistent timeout budgets, cancellation propagation and cooperative interruption for platform runtime operations.

## Non-responsibilities
Does not decide whether a business operation is safe to cancel, implement UI action rollback, or substitute timeout for post-action verification.

## Owner / consumers
Owner: 04-platform. Consumers: all resource-owning and orchestration domains through typed cancellation/deadline contracts.

## Allowed / forbidden dependencies
Allowed: injected monotonic clock, cancellation token and deadline types. Forbidden: unbounded blocking calls; resetting parent deadlines; swallowing cancellation; asynchronous thread termination as a cancellation mechanism.

## Inputs / outputs
Inputs: parent deadline, operation budget, cancellation reason, idempotence/reversibility and blocking boundary. Outputs: completed, cancelled, timed out, failed or unknown result with elapsed monotonic duration.

## Contract
Cancellation is cooperative and propagated through child tasks. Child deadline cannot exceed parent deadline. Every blocking operation declares whether cancellation is supported and its maximum response bound. Timeout does not imply the operation did not happen; state-changing operations require reconciliation and fresh evidence.

## Errors / uncertainty
Cancellation race, timeout after side effect, uninterruptible native call and unknown completion are distinct. No blind retry of a possibly completed action.

## Security / privacy
Cancellation tokens are unforgeable within the application boundary and cannot be supplied by untrusted external payloads. Diagnostics do not expose secrets.

## State / concurrency
Token state transitions are monotonic and thread-safe under the declared runtime. Multiple cancellation requests preserve the first reason or follow a documented priority rule.

## Lifecycle
Tokens and deadlines are scoped to operation lifetime and released after completion. Shutdown cancellation is bounded; non-cooperative operations are surfaced as unresolved rather than falsely reported as stopped.

## Traceability
Constitution §§1, 6–10, 8, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-INT-001, CAP-INT-002, CAP-QUAL-001, CAP-VAL-001.

## Tests
Cancel before/during/after operation; timeout inheritance; cancellation storm; native call delay; timeout after side effect; repeated cancellation; parent/child isolation; shutdown while blocked; no deadline extension; reconciliation requirement.

## Acceptance
Every blocking platform operation has a tested cancellation/deadline contract. NOT PROVEN.

## Benchmark rubric
Compare runtime cancellation semantics with CPython and fault-test patterns with pytest; trace context with OpenTelemetry Python where applicable. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
