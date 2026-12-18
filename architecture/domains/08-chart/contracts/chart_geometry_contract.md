# Chart Geometry Contract

**Specification ID:** CHART-CTR-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the versioned public contract for describing the measurable geometry of one visible MT5 chart region, including plot area, axes, coordinate spaces, scale and generation metadata.

## Non-responsibilities
Does not detect geometry from pixels, perform OS capture, move/resize windows, interpret market structure, draw chart objects or execute UI input.

## Owner and consumers
Owner: 08-chart. Producers: chart geometry and plot-area detection components. Consumers: coordinate transforms, viewport models, 10-market-structure, 11-intelligence, 13-drawing and 18-validation. Allowed dependencies: 03-contracts and evidence/region references from 06-observation. Forbidden: direct OS APIs, direct MT5 APIs, MQL5 bridge, external market data, drawing-object lifecycle ownership and market interpretation.

## Contract fields
ChartGeometry includes schema_version, geometry_id, chart_identity_ref, terminal_generation_ref, viewport_generation, source_evidence_id/hash, image-region reference, frame dimensions, plot-area bounds, axis bounds/regions, pixel coordinate convention, scale-model reference, DPI/display metadata, detection method/version, quality/uncertainty, timestamp and reason codes.

All coordinates declare origin, axis direction, units, inclusive/exclusive edge semantics and source coordinate space. A rectangle must have positive dimensions and lie within its declared parent region.

## Invariants
- Geometry is evidence-backed and bound to one chart identity and one viewport generation.
- Plot area excludes axes, toolbars, tabs and subwindows unless explicitly modeled.
- Axis labels and plot boundaries must be distinguishable from chart content; uncertain edges remain UNKNOWN.
- A geometry estimate is not a time/price mapping until scale and axis models are separately validated.
- Any window resize, DPI change, chart layout change, subwindow change, zoom, scroll or symbol/timeframe transition may invalidate relevant geometry.
- No silent extrapolation outside visible plot bounds.

## Errors and uncertainty
Missing axis, overlapping subwindows, cropped chart, low-resolution image, ambiguous plot boundary, inconsistent frame dimensions and stale viewport generation are explicit non-success outcomes.

## Security and lifecycle
Immutable geometry snapshots; no global mutable coordinate cache. Raw image retention is governed by 06-observation and 15-persistence. Geometry must not carry credentials or account data.

## Traceability
CAP-CHART-001 (chart identity/region and geometry observation) and CAP-CHART-002 (coordinate transform and invalidation). Contracts CT-CHART-001 and CT-CHART-002; supporting visual evidence CAP-VIS-001 and fresh capture CAP-OBS-002. Constitution §§17.2, 24.2 and 31; Chart Analysis Traceability mapping for 08-chart. Exact foundational CAP IDs and 41-section requirement IDs must be resolved from the normative register, not invented.

## Tests and acceptance
Test bounds, coordinate conventions, DPI scaling, multiple subwindows, axis exclusion, resize/layout changes, stale generations, cropped/occluded regions and uncertainty propagation. Real Windows/MT5 screenshots required for target geometry claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare image/geometry handling with Pillow, strict contract modeling with Pydantic, property tests with pytest and provenance with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.