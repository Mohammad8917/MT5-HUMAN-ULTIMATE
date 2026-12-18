# Observation Backpressure and Drop Policy

**Specification ID:** OBS-STREAM-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define how the observation stream applies bounded buffering and records any rejected, dropped or coalesced frame.

## Non-responsibilities
Does not control the platform capture adapter, decide analytical significance of frames, or silently discard evidence.

## Owner / consumers
Owner: 06-observation. Consumers: 04-platform capture adapter, image/OCR workers, 16-application and 15-persistence.

## Inputs / outputs
Inputs: frame sequence, byte size, freshness, queue capacity, consumer lag, event importance class and overload policy. Outputs: accepted, blocked, rejected, dropped or coalesced status with explicit reason and counters.

## Contract
Queue limits are both count- and memory-aware. Each stream declares overflow behavior. A frame may be coalesced for processing only if capture identity/time remain recorded and the freshness contract allows it. Safety/authorization events are never dropped under a generic frame policy. Every loss is measurable and auditable.

## Errors / uncertainty
Queue saturation, memory budget breach, slow consumer, stalled worker and shutdown produce explicit status. If loss accounting fails, stream health is UNKNOWN.

## Security / privacy
Bound payload size and prevent memory exhaustion. Do not retain dropped frame content unnecessarily; retain minimal metadata according to evidence policy.

## State / concurrency
Producer/consumer operations preserve sequence metadata. Concurrent drops and queue accounting are atomic under the declared runtime.

## Lifecycle
On overload, apply declared backpressure; on shutdown, stop admission and drain/cancel within a deadline. No unbounded queue growth.

## Traceability
Constitution §§6–10, 8, 22–24, 27–30, 40–41. CAP-OBS-002 primary; CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Producer faster than consumer; exact capacity; memory cap; dropped frame count; freshness under delay; repeated frames; meaningful transition preserved; cancellation; shutdown drain; stalled consumer; no silent loss.

## Acceptance
Requires measured frame rate, memory limits and loss policy on target Windows hardware. Numeric thresholds remain OPEN pending benchmark. NOT PROVEN.

## Benchmark rubric
Compare image buffering with Pillow, runtime queues with CPython and tests with pytest; telemetry counters with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
