# Frame Freshness Policy

**Specification ID:** OBS-CAP-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define when a captured frame is sufficiently current and correctly ordered for downstream observation.

## Non-responsibilities
Does not set market-data freshness, candle age, or chart-analysis validity; those belong to domain-specific contracts.

## Owner / consumers
Owner: 06-observation. Consumers: image/OCR pipeline, 08-chart, 16-application and 15-persistence.

## Inputs / outputs
Inputs: capture timestamp, monotonic capture sequence, target generation, processing timestamp, configured freshness window and clock metadata. Outputs: FRESH, STALE, OUT_OF_ORDER or UNKNOWN with measured age and reason.

## Contract
Freshness is measured from capture time using a monotonic source for elapsed duration; wall-clock UTC is retained for audit/provenance. A frame cannot be fresh if target generation changed, timestamp is missing/untrusted, sequence regressed or capture occurred before a required state change. Numeric freshness windows must be approved per consumer/action and are not invented here.

## Errors / uncertainty
Clock failure, missing sequence, non-monotonic ordering, stale cache, unknown target generation or inconsistent timestamps yields UNKNOWN/STALE. No timestamp substitution from processing time.

## Security / privacy
Reject caller-controlled future timestamps and unreasonable values. Freshness metadata must not expose personal information.

## State / concurrency
Sequence ordering is per target stream. Concurrent processing may complete out of order; result publication must preserve capture order or explicitly identify reordering.

## Lifecycle
Freshness policy version is attached to each verdict. Cache invalidation occurs on target/session/chart generation change.

## Traceability
Constitution §§4, 6–10, 17, 22–24, 27–30, 40–41. CAP-OBS-002, CAP-CHART-001/002, CAP-INT-002, CAP-OPS-001.

## Tests
Fresh boundary; stale frame; future timestamp; wall-clock jump; monotonic ordering; out-of-order processing; cache replay; target restart; session reconnect; stale pre-action frame rejected for post-action verification.

## Acceptance
Requires measured, approved freshness limits and end-to-end target evidence. NOT PROVEN.

## Benchmark rubric
Compare time semantics with CPython and evidence traceability with OpenTelemetry Python; test with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
