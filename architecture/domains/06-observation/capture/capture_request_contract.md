# Capture Request Contract

**Specification ID:** OBS-CAP-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the typed request that asks the platform capture adapter for one bounded visual frame.

## Non-responsibilities
Does not capture pixels, identify MT5 terminal semantics, perform OCR, or store evidence durably. 04-platform implements the capture adapter; 07-terminal supplies verified target identity.

## Owner / consumers
Owner: 06-observation for request semantics. Consumer: 04-platform capture adapter; callers include 16-application observation orchestration.

## Dependencies
Allowed: 03-contracts evidence/operation contracts, 07-terminal target reference, 04-platform capture capability. Forbidden: direct Windows APIs, raw HWND from arbitrary callers, MT5 API/MQL5, network capture, market data.

## Inputs / outputs
Inputs: target identity/generation, approved surface/region, requested pixel format/limits, deadline/cancellation and correlation ID. Output: capture result with frame bytes/reference, metadata and explicit status.

## Contract fields
Request ID, target reference, surface scope, coordinate-space declaration, max width/height/pixel count/bytes, desired format, freshness constraint, deadline, cancellation token and privacy classification. Defaults must be safe and bounded.

## Errors / uncertainty
Unsupported target/surface, permission denied, invalid region, limit exceeded, timeout, cancellation, empty frame and platform error are distinct results. UNKNOWN never means valid frame.

## Security / privacy
Only approved visible surfaces; no secure-desktop bypass. Request is validated and bounded before adapter call. No untrusted arbitrary window handle or path.

## State / concurrency
Request is immutable and single-use. Duplicate request IDs are rejected or idempotently correlated according to an explicit contract. Concurrent requests are bounded.

## Lifecycle
One request acquires/releases capture resources within the adapter call scope. Cancellation and shutdown propagate; caller does not assume completion after timeout.

## Traceability
Constitution §§2, 6–10, 22–24, 27–30, 40–41. CAP-OBS-002 primary; CAP-OBS-001 target prerequisite; CAP-OPS-001 lifecycle; CAP-QUAL-001/CAP-VAL-001.

## Tests
Valid request; missing target; stale generation; out-of-bounds region; pixel/byte limit; unsupported format; timeout; cancellation; duplicate ID; locked session; no hidden surface; no API/network fallback.

## Acceptance
Contract tests plus real Windows capture adapter evidence; this contract alone does not satisfy CAP-OBS-002. NOT PROVEN.

## Benchmark rubric
Compare schema validation with Pydantic and image boundaries with Pillow; test with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
