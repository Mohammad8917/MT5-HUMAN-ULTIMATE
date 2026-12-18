# Concurrency and Thread-Safety Policy

**Specification ID:** PLAT-RUNTIME-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Set the platform-wide rules for task/thread ownership, shared-state synchronization, reentrancy and safe use of native extensions.

## Non-responsibilities
Does not select application-level parallelism, own worker implementation, or claim free-threaded Python support.

## Owner / consumers
Owner: 04-platform. Consumers: all domains that create threads/tasks or share mutable state, through architecture and lifecycle contracts.

## Allowed / forbidden dependencies
Allowed: explicit synchronization primitives and immutable message passing; per-instance configuration. Forbidden: hidden global mutable state; reliance on GIL as lock; unsafe sharing of GUI handles; concurrent mutation of third-party global configuration; cross-thread UI calls unless the API explicitly permits them.

## Inputs / outputs
Inputs: concurrency topology, state ownership, thread affinity, cancellation, callback contract and extension compatibility. Outputs: documented synchronization/affinity policy and testable thread-safety guarantees.

## Required rules
Every mutable object has one owner or explicit synchronization. Prefer immutable snapshots and message passing. UI/window/input APIs must obey documented thread affinity. Native libraries and OCR engines must be configured per instance or process-isolated; global settings must not be changed concurrently. Callbacks must specify execution thread, reentrancy and exception handling.

## Free-threaded Python
Free-threaded builds are evaluation-only. Support requires complete testing of all native extensions, dependencies, callbacks, synchronization and resource lifecycle under the exact build. Locks in application code do not prove dependency safety.

## Errors / uncertainty
Race detection, deadlock, unexpected callback thread, reentrancy violation, or unknown extension safety is a blocking failure. Never silently retry a non-idempotent operation after a race/timeout.

## Security / privacy
Concurrency defects can bypass authorization or corrupt evidence. Authorization state and target identity must be immutable and revalidated at the action boundary. Avoid logging sensitive shared state.

## Lifecycle
Threads/tasks must be owned, named, cancellable, joined/awaited with deadlines and cleaned up. Daemon threads are not a substitute for shutdown. No orphaned child processes.

## Traceability
Constitution §§5–10, 19, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-INT-001, CAP-INT-002, CAP-QUAL-001, CAP-VAL-001.

## Tests
Race/stress; reentrancy; deadlock timeout; cancellation; callback affinity; shared mutable config; shutdown while busy; native-extension compatibility; thread identity enforcement; free-threaded tests kept in a separate non-supporting workflow until approved.

## Acceptance
All shared mutable state and thread-affine APIs have verified contracts; no unsupported concurrency claim. NOT PROVEN.

## Benchmark rubric
Compare semantics with CPython and concurrency tests with pytest; assess telemetry context propagation with OpenTelemetry Python. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
