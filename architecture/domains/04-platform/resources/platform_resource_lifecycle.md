# Platform Resource Lifecycle

**Specification ID:** PLAT-RESOURCE-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the common lifecycle vocabulary and ownership rules for resources created by platform adapters. This is a policy contract, not a generic resource manager implementation.

## Non-responsibilities
Does not own concrete screenshot handles, OS processes, event subscriptions, database connections, application tasks or domain workflows. Their owning domains retain concrete lifecycle ownership.

## Owner / consumers
Owner: 04-platform. Consumers: 05-interaction, 06-observation, 07-terminal, 15-persistence and 16-application through 03-contracts.

## Allowed / forbidden dependencies
Allowed: typed lifecycle contracts and standard-library resource primitives. Forbidden: importing concrete adapter internals across domains; global registries without explicit ownership; hidden finalizer-based correctness; cross-thread close without a contract.

## Inputs / outputs
Input: resource identity/type, owner, acquisition context, deadline, cancellation token, cleanup operation and dependencies. Output: lifecycle state transition and structured cleanup evidence.

## Lifecycle model
States must distinguish NEW, ACQUIRING, ACTIVE, CLOSING, CLOSED, FAILED and UNKNOWN. Legal transitions are explicit; CLOSED requires confirmed release. UNKNOWN is not CLOSED. Each resource has one owner and a documented transfer rule; absent transfer support, ownership is non-transferable.

## Errors / uncertainty
Acquisition failure, partial acquisition, cleanup failure, owner crash, cancellation race and dependency loss are typed outcomes. Cleanup is repeat-safe where possible. If release cannot be confirmed, surface UNKNOWN and block unsafe reuse.

## Security / privacy
Resource metadata must not leak secrets, screenshots or credentials. Handles and process IDs are treated as sensitive operational data; logs use stable internal identifiers and redaction.

## State / concurrency
Lifecycle transitions must be serialized or protected by an explicit concurrency contract. Duplicate close, concurrent use-after-close, reentrant cleanup and cancellation races must be safe and tested.

## Lifecycle / performance
No unbounded wait during shutdown. Cleanup has deadlines and bounded retries only where idempotence is proven; no blind retry. Measure acquisition and cleanup latency on representative Windows workloads.

## Traceability
Constitution §§6–10, 8, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Required tests
Transition-table tests; property tests for invalid transitions; duplicate close; partial acquisition; cancellation at every transition; owner failure; dependency-order cleanup; timeout; cleanup exception; repeated start/stop; resource leak checks.

## Acceptance evidence
Typed contract, ownership map, architecture tests, fault-injection results, shutdown measurements and real platform evidence. NOT PROVEN until supplied.

## Benchmark rubric
Review lifecycle patterns against CPython resource semantics, pytest fault testing and OpenTelemetry lifecycle diagnostics. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. Release BLOCKED.
