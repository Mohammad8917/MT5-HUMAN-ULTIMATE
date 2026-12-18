# Worker and Task Lifecycle

**Specification ID:** PLAT-RUNTIME-014  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define lifecycle and ownership requirements for application-managed worker threads and asynchronous tasks.

## Non-responsibilities
Does not decide domain scheduling priorities, implement business jobs, own event schemas or choose a process architecture.

## Owner / consumers
Owner: 04-platform. Consumers: 06-observation, 05-interaction, 16-application and any domain creating worker/task execution.

## Allowed / forbidden dependencies
Allowed: typed task/worker contracts, injected executor/scheduler and cancellation/deadline primitives. Forbidden: detached fire-and-forget tasks without an owner; hidden global executors; daemon threads as cleanup; UI work on arbitrary workers; unbounded task creation.

## Inputs / outputs
Inputs: task identity, owner scope, execution context, capacity, priority, deadline, cancellation and result/error contract. Outputs: task state, result/failure, completion timestamp and lifecycle diagnostics.

## Contract
States are explicit: CREATED, QUEUED, RUNNING, CANCELLING, SUCCEEDED, FAILED, CANCELLED, TIMED_OUT or UNKNOWN. Every task has an owner and bounded admission. Exceptions are observed; no unhandled task exception may disappear. Thread-affine platform operations are marshalled through their owning adapter.

## Errors / uncertainty
Executor saturation, worker crash, task exception, cancellation race, deadlock and unknown completion are distinct outcomes. Dependent work must stop on unknown prerequisite state.

## Security / privacy
Task context must not leak secrets between unrelated operations. Validate work item size and prevent untrusted payloads from creating arbitrary tasks.

## State / concurrency
Shared state is immutable or synchronized. Task result publication and cancellation are race-safe. Correctness must not depend on the GIL; free-threaded support remains separately gated.

## Lifecycle
Start only after dependencies are ready; stop admission before shutdown; cancel/drain according to deadline; join/await workers; release executor resources; report incomplete tasks. Repeated start/stop is deterministic.

## Traceability
Constitution §§5–10, 8, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 and CAP-OBS-002 where capture workers are involved.

## Tests
Task state transitions; bounded admission; queue saturation; exception observation; cancellation; worker crash; thread affinity; shutdown while busy; repeated start/stop; no orphan task/thread; concurrent result publication; free-threaded evaluation separate from support.

## Acceptance
Requires task/worker contract tests, stress/fault injection, resource bounds and clean Windows shutdown evidence. NOT PROVEN.

## Benchmark rubric
Compare task/runtime semantics with CPython, lifecycle telemetry with OpenTelemetry Python, and concurrency test strategy with pytest. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
