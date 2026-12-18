# Windows Screen Capture Adapter

**Specification ID:** PLAT-WIN-005  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Provide a bounded, read-only Windows screen-capture adapter that returns image bytes plus trustworthy capture metadata to the observation pipeline.

## Non-responsibilities
Does not identify MT5 charts, perform OCR, infer symbol/timeframe, map chart coordinates, authorize UI actions, store evidence permanently or capture hidden/protected surfaces through bypass techniques.

## Owner / consumers
Owner: 04-platform. Consumer: 06-observation through the screenshot/capture contract. 08-chart consumes normalized metadata only through its own observation contracts.

## Allowed / forbidden dependencies
Allowed: documented Windows capture APIs behind an adapter; Pillow/image buffer boundary only where approved; 03-contracts capture/evidence metadata. Forbidden: direct imports by market-analysis domains; MT5 API/MQL5; hidden desktop bypass; unbounded frame queues; global mutable capture configuration.

## Inputs / outputs
Inputs: verified interactive session, approved target/display region, capture mode, size limits, deadline and cancellation. Outputs: immutable frame payload/reference, dimensions, pixel format, display/monitor identity, capture timestamp, sequence/generation, source surface and capture status.

## Contract
Capture must be explicit about target surface and coordinate space. A frame is fresh only when its capture time/sequence and source identity satisfy the consumer freshness policy. Partial, blank, stale, occluded or inaccessible captures are not silently treated as valid evidence. No screenshot is a guarantee that a particular chart or symbol is present.

## Errors / uncertainty
Access denied, locked/disconnected desktop, unsupported surface, zero-size frame, timeout, partial capture, API failure and display topology race are distinct typed outcomes. Unknown capture state blocks dependent analysis and interaction.

## Security / privacy
Capture only the minimum approved region. Do not bypass secure desktop or OS privacy boundaries. Bound dimensions, pixel count and memory; restrict temporary buffers; avoid raw screenshot logging; apply retention/redaction policy in 15-persistence.

## State / concurrency
Capture sessions are scoped to a verified display/session. Concurrent capture is bounded and serialized where API/session requirements demand it. Image buffers are immutable after publication or defensively copied.

## Lifecycle
Acquire capture resources per documented scope; release handles and buffers deterministically. Cancellation and shutdown have bounded completion. Session/display changes invalidate active capture assumptions.

## Traceability
Constitution §§2, 6–10, 8, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-002, CAP-VIS-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Real Windows capture; locked/disconnected session; wrong display; multi-monitor and mixed DPI; resize/topology change; zero/partial/blank frame; high resolution memory bounds; repeated capture cleanup; cancellation; stale sequence; privacy boundary; no hidden-surface bypass.

## Acceptance
Requires real Windows desktop evidence, capture metadata integrity, freshness tests, memory/resource bounds and security review. CAP-OBS-002 remains NOT PROVEN until end-to-end evidence is accepted.

## Benchmark rubric
Compare image buffer handling with Pillow, platform behavior with CPython and adapter/fault tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
