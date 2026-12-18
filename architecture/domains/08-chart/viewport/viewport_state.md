# Viewport state model

**Specification ID:** CHART-VIEW-002  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Define the current visible time/price window, scroll/zoom/shift attributes and observation freshness.

## 2. Non-responsibilities

No market interpretation, trading recommendation, drawing-object ownership/lifecycle, native tool inventory, UI input execution, human authorization, persistence implementation or application orchestration. No MT5 Python API, MQL5 bridge, external market-data source or claims about hidden candle/tick/depth/order-book history.

## 3. Owner and consumers

Owner: 08-chart. Allowed consumers: 05-interaction, 06-observation, 11-intelligence, 13-drawing, 14-safety. Public versioned contracts only; no private cross-domain imports and no cycles.

## 4. Allowed and forbidden dependencies

Allowed: chart identity and geometry contracts, fresh observation/evidence references, immutable numeric/time values and injected ports. Forbidden: direct OS input, direct MT5 APIs, network data, mutable global state, stale coordinate caches and assumptions not supported by visible evidence.

## 5. Inputs and outputs

Inputs: identified chart snapshot, fresh frame reference and hash, visible axis labels/ticks, plot bounds, scale mode, viewport generation and observation timestamp. Outputs: immutable visible-range model with units, boundary semantics, confidence/uncertainty, evidence provenance and validity generation. Missing or contradictory observations produce UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-CHART-001; CAP-CHART-002; CT-CHART-001; CT-CHART-002. Related contracts: CT-CHART-001 and CT-CHART-002. Viewport state must be bound to fresh evidence and a single chart identity; inferred ranges are marked as estimates.

Every range declares whether endpoints are observed, estimated or unknown; estimates include method/version and uncertainty. Axis scale mode, gaps, non-trading intervals, compressed time, and subwindow boundaries must be represented explicitly. No unsupported interpolation or extrapolation. Evidence outside the viewport is unavailable unless independently captured through an authorized fresh observation.

## 7. Errors and uncertainty

Classify stale frame, target mismatch, unreadable labels, unsupported axis mode, ambiguous plot bounds, non-monotonic ticks, gaps, invalid numeric values, generation mismatch and cancellation. Never silently substitute a prior range or synthetic interval.

## 8. Security and privacy

Treat pixels and OCR as untrusted. Minimize capture and retention, redact account/personal details, and enforce approved data handling. Range data cannot authorize any action; order/account actions remain prohibited.

## 9. State, concurrency and lifecycle

Range snapshots are immutable and scoped to chart identity, evidence frame and viewport generation. Concurrent updates are serialized or proven safe. Invalidate on relevant zoom, scroll, shift, scale, axis, layout, resize or target changes. Bound caches and release capture resources deterministically.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-CHART-001/002 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-VERIFY and G-LIFECYCLE; Advanced Market Structure PH-01 for visible-range prerequisites. Exact Section 41 links remain in the central traceability register; no blanket 41-section claim is made here.

## 11. Required tests

Unit tests for range invariants and endpoint semantics; property-based tests for monotonicity/bounds; contract tests for CT-CHART-001/002; integration tests on actual supported MT5 builds; fixtures for weekends/gaps, compressed scales, multiple subwindows, axis changes and unreadable labels; stale evidence/generation tests; negative tests proving UNKNOWN for ambiguity and unseen data. No skipped or weakened tests.

## 12. Acceptance evidence

Capture commit/build/configuration, OS/MT5/display version, chart identity, frame hashes, recognition method/version, fixture corpus, exact test commands/output, expected/actual range and independent reviewer. Synthetic fixtures do not prove target-runtime behavior. Accuracy/tolerance thresholds remain OPEN pending an approved representative corpus.

## 13. Benchmark rubric

Use relevant practices from Pillow (image measurement), Pydantic (strict range validation), pytest (edge-case/property tests), CPython (numeric semantics) and OpenTelemetry Python (provenance). This is a quality rubric, not a global ranking claim.
