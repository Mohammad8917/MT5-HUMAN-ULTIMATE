# Windows Display Metadata Adapter

**Specification ID:** PLAT-WIN-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Expose a read-only, normalized snapshot of display topology and metadata needed by observation and chart-coordinate consumers.

## Non-responsibilities
Does not capture screen pixels, calculate chart geometry, move windows, change display settings or perform mouse input.

## Owner / consumers
Owner: 04-platform. Consumers: 06-observation and 08-chart through typed display metadata contracts; 05-interaction only for safe target validation.

## Allowed / forbidden dependencies
Allowed: documented Windows display/DPI APIs behind this adapter and 03-contracts. Forbidden: direct imports by domain logic; display configuration mutation; assumptions of one monitor or fixed DPI; coupling to MT5 chart semantics.

## Inputs / outputs
Inputs: OS display enumeration and session context. Outputs: immutable snapshot of monitor identity, bounds, effective/raw DPI where available, scale, orientation, primary status and query timestamp.

## Contract
Coordinates declare their space and units. Monitor identity must be stable for the snapshot lifetime or explicitly marked ephemeral. Missing metadata is represented as unknown, not guessed. Topology changes create a new generation and invalidate dependent coordinate mappings.

## Errors / uncertainty
Enumeration failure, partial monitor data, unsupported DPI API or hot-plug race yields typed incomplete/unknown status. Consumers must not use stale coordinates after topology generation changes.

## Security / privacy
Do not expose unnecessary device serials or identifying hardware metadata. No screen content is returned by this adapter.

## State / concurrency
Snapshots are immutable. Concurrent enumeration is bounded and does not mutate process-global DPI awareness after startup without explicit approved policy.

## Lifecycle
Display-change notifications are owner-scoped and unsubscribed on shutdown. No persistent handle leaks.

## Traceability
Constitution §§2, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-002, CAP-CHART-002, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Single/multi-monitor; mixed DPI; scaling changes; rotation; hot plug/unplug; remote session; partial API failure; coordinate-space labeling; topology generation invalidation; no display mutation.

## Acceptance
Requires real Windows tests on every claimed display configuration. NOT PROVEN.

## Benchmark rubric
Compare image/display coordinate discipline with Pillow and platform abstraction with CPython; test strategy with pytest. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
