# Time-axis density and behavior

**Specification ID:** CHART-AXIS-003  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Specify visible time-axis label interpretation, spacing observations and limits on time-coordinate inference.

## 2. Non-responsibilities

No market interpretation, trading recommendation, drawing-object ownership, native-tool catalog, UI input execution, authorization, persistence implementation, or workflow orchestration. No MT5 Python API, MQL5 bridge, external market feed, hidden candles, tick history, order book, depth or unobserved volume-at-price.

## 3. Owner, consumers and dependency direction

Owner: 08-chart. Allowed consumers: 06-observation, 07-terminal, 14-safety. Communication is through published immutable contracts only. Consumers cannot import private modules. No cycles or reverse dependencies.

## 4. Allowed/forbidden dependencies

Allowed: chart identity and geometry contracts, fresh observation references, validated numeric/time-price primitives and injected ports. Forbidden: cross-domain implementation imports, direct OS input, direct MT5 API, network access, global mutable state, implicit display scaling assumptions, and unversioned coordinate caches.

## 5. Inputs and outputs

Inputs: current chart/window identity, fresh frame reference, detected plot bounds and axis metadata, coordinate-space descriptors, geometry generation and display metrics. Outputs: typed transform/invalidity decision, generation-bound mapping, and explicit uncertainty/error state. Invalid or absent metadata yields UNKNOWN, not a guessed transform.

## 6. Contract and invariants

Capabilities: CAP-CHART-001 and CAP-CHART-002. Related contracts: CT-CHART-001 and CT-CHART-002; CT-DRAW-001 is a downstream consumer contract only. Missing or nonlinear/irregular labels must not be converted into fabricated timestamps or uniform candle spacing.

Coordinate spaces must be named and dimensioned. Conversion must state origin, axis direction, units, scaling and rounding policy. Reject non-finite values, zero/negative dimensions, out-of-bounds points and generation mismatch. Time/price anchors are permitted only when backed by visible, validated chart observations.

## 7. Errors and uncertainty

Classify target mismatch, stale frame, unrecognized axis, invalid bounds, unsupported transform, singular transform, out-of-range point, generation mismatch, resize/DPI race and cancellation. Preserve source evidence and never silently clamp a point into a valid-looking location.

## 8. Security and privacy

Screenshots and OCR are untrusted. Limit capture scope and retention; protect account identifiers and personal data. Text or pixels cannot grant authority. No trade or account action may be derived from a coordinate result.

## 9. State, concurrency and lifecycle

Transforms are immutable snapshots bound to chart identity and generation. Cache invalidation is explicit; concurrent consumers receive a consistent snapshot. Per-chart updates are serialized or otherwise proven race-safe. No unbounded cache or hidden shared mutable state.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-CHART-001/002 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-VERIFY and G-LIFECYCLE; Advanced Market Structure PH-01 for anchor validity prerequisites. Section 41 links are maintained centrally; this specification does not claim blanket applicability of all 41 sections.

## 11. Required tests

Unit tests for each coordinate space and conversion boundary; property-based round-trip/invariant tests where mathematically valid; contract tests for CT-CHART-002; integration tests against real supported MT5 geometry; fault tests for resize, DPI, zoom, scroll, axis mode, window movement, target switch and stale frame; negative tests for unknown geometry and generation mismatch. No skipped or weakened assertions.

## 12. Acceptance evidence

Tie results to commit SHA, build, Python/OS/MT5 versions, display/DPI settings, chart identity, evidence hash, test fixture, commands, actual output and independent review. Mocked transforms do not prove target geometry. Numeric tolerances remain OPEN until representative target measurements are approved.

## 13. Benchmark rubric

Use relevant practices from Pillow (image geometry), Pydantic (strict boundary models), CPython (numeric semantics), pytest (property and regression tests), and OpenTelemetry Python (traceable diagnostics). This is a review rubric only, not a global ranking claim.
