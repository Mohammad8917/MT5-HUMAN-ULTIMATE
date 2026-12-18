# Chart Snapshot Contract

**Specification ID:** CHART-CTR-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define one immutable, coherent snapshot of the visible chart identity and chart state at a specific evidence time and viewport generation.

## Non-responsibilities
Does not capture the screen, infer unseen candles, calculate market structure, persist data directly, modify chart settings or authorize navigation.

## Owner and dependencies
Owner: 08-chart. Consumers: 10-market-structure, 11-intelligence, 12-analysis-tools, 13-drawing, 16-application and 18-validation. Depends on 03-contracts, 06-observation evidence references and 07-terminal identity/generation references. Forbidden: direct OS APIs, MT5 Python API, MQL5 bridge, broker/network data, private imports from other domains and direct database access.

## Snapshot schema
ChartSnapshot contains snapshot_id/schema_version, terminal identity and generation, chart identity, observed symbol and timeframe, chart region, geometry reference, viewport state/generation, scale/axis references, visible time and price range estimates, visible display/layout mode, source evidence ID/hash, capture timestamp, freshness verdict, observation method/version, per-field confidence/uncertainty and missing/conflicting field markers.

Every field includes provenance and observation status. Raw OCR text is distinguishable from normalized interpretation. Unknown values remain UNKNOWN.

## Coherence rules
- Every component must refer to the same terminal generation, chart identity and compatible viewport generation.
- A symbol/timeframe label from a different frame or stale capture cannot be combined into the snapshot.
- Geometry and viewport data must originate from the same compatible evidence cycle.
- The snapshot describes only the visible UI state; no hidden bars, tick history, order book, volume-at-price or external feed data.
- A change in symbol, timeframe, zoom, scroll, chart shift, scale mode, display mode or layout requires a new snapshot and invalidates affected mappings.
- Snapshot immutability: corrections create a superseding snapshot with provenance.

## Errors
Reject unsupported schema, mixed evidence generations, invalid references, hash mismatch and impossible geometry. Partial evidence produces an explicitly incomplete snapshot, never a silently completed one.

## Security and concurrency
Immutable publication; no mutable shared snapshot object. Snapshot IDs are unique. Retention and access are delegated through 15-persistence ports. No secrets/account identifiers.

## Traceability
CAP-CHART-001 and CAP-CHART-002 primary; supporting CAP-OBS-002, CAP-VIS-001, CAP-DATA-001 and CAP-VAL-001. Contracts CT-CHART-001, CT-CHART-002 and supporting CT-VIS-001/002. Constitution §§17.2, 24.2, 31; Chart Analysis Traceability mapping. Exact 41-section IDs must be registered centrally.

## Tests and acceptance
Test same-frame coherence, mixed-frame rejection, generation mismatch, missing labels, stale evidence, layout changes, serialization/version compatibility, immutable publication and provenance. Actual target captures required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare strict snapshot schemas with Pydantic, immutable state with CPython, contract tests with pytest and evidence correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.