# Image Resource Limits

**Specification ID:** OBS-IMAGE-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define hard resource boundaries for image decode, crop, transform, OCR preparation and frame retention.

## Non-responsibilities
Does not choose system-wide performance targets without benchmark, own queue policy, or define persistent evidence retention.

## Owner / consumers
Owner: 06-observation. Consumers: capture validation, image processing, OCR and 04-platform runtime buffering.

## Inputs / outputs
Inputs: encoded byte size, dimensions, pixel count, channel count, decode expansion, operation deadline, memory budget and concurrency level. Outputs: accepted/rejected processing admission and measured resource usage.

## Contract
Limits must cover compressed bytes, decoded pixels, channels, crop size, intermediate copies, concurrent tasks, per-frame memory and processing time. Values are configuration/ADR governed and measured on declared target hardware; do not invent constants in this specification. Any operation exceeding a limit is rejected before unbounded allocation.

## Errors / uncertainty
Oversize image, decode expansion, memory pressure, deadline, allocation failure and missing budget are explicit. Unknown budget blocks processing in production mode.

## Security / privacy
Treat all image bytes as untrusted. Defend against decompression bombs, malformed dimensions, integer overflow and CPU exhaustion. No unbounded cache or debug image dump.

## State / concurrency
Aggregate memory budget accounts for concurrent tasks, not just per-image limits. Admission control is atomic and bounded.

## Lifecycle
Intermediate buffers are released after use; cache eviction follows explicit byte/count/time policy. Shutdown stops new work and drains/cancels within deadline.

## Traceability
Constitution §§6–10, 8, 22–24, 27–30, 40–41. CAP-VIS-001, CAP-OBS-002, CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001.

## Tests
Oversize compressed image; huge dimensions; high channel count; decompression bomb; concurrent decode saturation; memory limit; allocation failure; cancellation; cache eviction; leak detection; shutdown under load.

## Acceptance
Requires measured resource budgets on supported Windows hardware and adversarial image tests. NOT PROVEN.

## Benchmark rubric
Compare memory/resource handling with Pillow and runtime behavior with CPython; stress tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
