# Chart Domain (08-chart)

**Domain ID:** DOM-08-CHART  
**Owner:** Chart Engine  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and target-runtime gates pass.

## Single responsibility

Own the visual identity of an MT5 chart and the evidence-backed model of its visible geometry, axes, scale, viewport, display/layout state, coordinate spaces, time/price mapping, and invalidation generations. Publish immutable, versioned chart contracts for downstream consumers.

## Explicit non-responsibilities

This domain does not interpret market structure, synthesize multi-timeframe analysis, recommend trades, own drawing-object lifecycle, catalog native MT5 tools, execute mouse/keyboard input, authorize sensitive actions, or own persistence/application orchestration. It must not use the MT5 Python API, an MQL5 bridge, broker APIs, external market data, hidden candle history, tick history, order-book/depth data, or unobserved volume-at-price.

## Public contracts

- `CHART-CTR-001` — chart geometry contract.
- `CHART-CTR-002` — coherent chart snapshot contract.
- `CT-CHART-001` — chart identity/region and geometry observation traceability.
- `CT-CHART-002` — coordinate transform and invalidation traceability.

Contracts must remain immutable/versioned at publication boundaries; schema changes require compatibility review and corresponding contract tests.

## Dependency direction

Allowed inputs are verified terminal/window identity from 07-terminal and fresh visual evidence from 06-observation, through approved contracts. Downstream consumers may include 10-market-structure, 11-intelligence, 12-analysis-tools, 13-drawing, 16-application and 18-validation, but only through public contracts. No consumer may import private implementation. No cycles are permitted.

The Chart domain does not call 05-interaction to perform UI actions. Interaction owns execution and post-action verification. Chart Engine only describes and validates observed chart state and publishes state/geometry contracts.

## Safety and evidence invariants

- Every chart state is bound to one verified chart identity, evidence frame and compatible geometry/viewport generation.
- Pixel mappings are ephemeral and invalidated by relevant symbol/timeframe, zoom, scroll, resize, DPI, window, axis, display-mode or layout changes.
- Unknown, stale, conflicting or occluded observations remain UNKNOWN/ABSTAIN.
- Visible chart evidence is the only current-scope source; unseen bars and external data are not inferred.
- Chart state or a drawing proposal never authorizes an action. Human confirmation and the allowlisted visual-only interaction policy remain mandatory.
- User-owned or ambiguously owned drawing objects are outside this domain and must remain protected.

## Normative traceability

Primary capabilities: CAP-CHART-001 and CAP-CHART-002. Supporting foundational CAP relationships are defined in the PH-01 Capability Acceptance Matrix and the central Chart Analysis Traceability document. Governing sources: Engineering Constitution 2026; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; Capability Acceptance Matrix PH-01. Exact 41-section requirement mapping is a central-register obligation and must not be approximated by generic section references.

## Required verification

Unit/property tests for geometry and coordinate invariants; contract tests for CT-CHART-001/002; integration tests against actual supported Windows/MT5 builds; freshness, generation and invalidation tests; ambiguity/abstention tests; concurrency and lifecycle tests; independent target evidence with commit/build/configuration, screenshot hashes, commands and actual results. Mock-only evidence cannot establish target-runtime acceptance.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, Pillow, pytest and OpenTelemetry Python for explicit state semantics, strict contracts, image geometry, deterministic testing and provenance. This is a domain-specific review rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
