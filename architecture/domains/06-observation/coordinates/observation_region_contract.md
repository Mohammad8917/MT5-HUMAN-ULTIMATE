# Observation Region Contract

**Specification ID:** OBS-REGION-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define typed rectangular/region references used to identify where an observation was extracted within a source frame.

## Non-responsibilities
Does not calculate chart geometry, convert pixels to price/time, define OCR semantics, or authorize input coordinates. 08-chart owns chart coordinate transforms.

## Owner / consumers
Owner: 06-observation. Consumers: OCR/image processing, 08-chart and evidence persistence through 03-contracts.

## Allowed / forbidden dependencies
Allowed: frame dimensions, coordinate-space contract and immutable evidence identity. Forbidden: using screen coordinates without explicit conversion; region outside source frame; implicit DPI conversion; untyped tuples or ambiguous origin conventions.

## Inputs / outputs
Inputs: frame ID/hash, coordinate space, origin, units, bounds and optional region purpose. Outputs: validated immutable region reference tied to exact frame dimensions and generation.

## Contract
Coordinate space must identify source frame pixel space, origin and boundary convention. Bounds must be finite, non-negative and contained within the frame. Empty/degenerate regions are invalid unless a specific contract permits them. Regions cannot be reused across frames with different dimensions/generation without explicit transform evidence.

## Errors / uncertainty
Out-of-bounds, mismatched frame, stale generation, invalid coordinate convention, non-finite value or missing dimensions yields INVALID/UNKNOWN.

## Security / privacy
Region extraction must not expand beyond approved capture surface. Prevent integer overflow and oversized crop allocations. Avoid storing unnecessary screen regions.

## State / concurrency
Region values are immutable and frame-bound. No mutable shared coordinate cache.

## Lifecycle
Region reference lifetime follows source evidence retention. It becomes invalid when the frame reference is unavailable or integrity fails.

## Traceability
Constitution §§6–10, 17, 22–24, 27–30, 31–34, 40–41. CAP-VIS-001 primary; CAP-OBS-002 source; CAP-CHART-002 consumer boundary.

## Tests
Corners/interior; exact boundary; out-of-bounds; zero area; NaN/infinity; integer overflow; frame dimension mismatch; resize; DPI change; stale generation; round-trip serialization.

## Acceptance
Requires coordinate convention tests and integration with 08-chart contracts. NOT PROVEN.

## Benchmark rubric
Compare image-region handling with Pillow and typed validation with Pydantic; tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
