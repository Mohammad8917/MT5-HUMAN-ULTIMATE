# Input Timing and Cancellation

**Specification ID:** INT-INPUT-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define bounded timing, sequencing, cancellation and release semantics for a single authorized mouse/keyboard interaction.

## Non-responsibilities
Does not set arbitrary delays to compensate for unreliable UI, decide action authorization, or assume an input event completed because the OS accepted it.

## Owner / consumers
Owner: 05-interaction. Consumers: 04-platform input adapter, 14-safety, 07-terminal and 06-observation.

## Allowed / forbidden dependencies
Allowed: monotonic deadlines, cancellation contracts, action envelopes and adapter results. Forbidden: fixed sleeps as correctness proof; unbounded wait; automatic repeated input; background macros; thread termination to cancel an input.

## Inputs / outputs
Inputs: action, expected precondition, maximum duration, per-step deadline, cancellation token and target generation. Outputs: accepted/rejected/timeout/cancelled/unknown dispatch result and timing diagnostics.

## Contract
Use monotonic time for durations. Every wait is bounded and tied to an observable condition where possible. If the OS call may have delivered input before timeout/cancellation, outcome is UNKNOWN and must be reconciled with a fresh capture. Cancellation prevents not-yet-dispatched steps; it cannot claim to undo a delivered event.

## Errors / uncertainty
Input API delay, focus loss, target destruction, deadline exhaustion and cancellation race are distinct. No blind retry after uncertain delivery.

## Security / privacy
No long-running key holds, arbitrary sequences or hidden background execution. Sensitive key entry is outside the product scope.

## State / concurrency
Input operations are serialized per desktop/session. Button/key-down state must be paired with safe release handling; concurrent actions cannot interleave.

## Lifecycle
Each action has a bounded start/dispatch/settle/verify lifecycle. Cancellation releases held state where safe, captures evidence if possible and records UNKNOWN otherwise.

## Traceability
Constitution §§1–2, 5–10, 8, 22–24, 26–30, 40–41. CAP-INT-001, CAP-INT-002 and CAP-OPS-001.

## Tests
Deadline boundary; slow OS; cancel before/during/after dispatch; possible-delivery timeout; held key/button release; focus loss; concurrent action serialization; no blind retry; monotonic clock jump immunity.

## Acceptance
Requires actual Windows input timing/fault tests; timing thresholds must be measured and approved, not invented. NOT PROVEN.

## Benchmark rubric
Compare runtime timing with CPython and test control with pytest; trace correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
