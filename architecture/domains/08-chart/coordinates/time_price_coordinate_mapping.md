# Time-price coordinate mapping

**Specification ID:** CHART-COORD-004  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Specify conversion and binding of observed time/price anchors to current chart pixel coordinates.

## 2. Non-responsibilities

This specification excludes market-structure interpretation, intelligence, trading recommendations, drawing-object ownership/lifecycle, native tool inventory, raw OS input, human authorization, persistence implementation and application orchestration. No MT5 Python API, MQL5 bridge, external market data or hidden chart data is allowed.

## 3. Ownership and consumers

Owner: 08-chart. Allowed consumers: 05-interaction, 06-observation, 13-drawing, 14-safety. Cross-domain use is through approved published contracts only. No imports of private internals and no dependency cycles.

## 4. Dependency policy

Allowed: typed chart/observation contracts, immutable geometry values, explicit evidence references and injected recognition ports. Forbidden: direct UI automation, external network/data sources, other-domain internals, unvalidated image globals, shared mutable caches and implicit coordinate assumptions.

## 5. Inputs and outputs

Inputs: identified chart snapshot, fresh screenshot/frame reference, visible labels/axes/plot features, display metrics and current geometry generation. Outputs: immutable geometry/scale/navigation observation, confidence and uncertainty reasons, evidence provenance, and explicit validity interval/generation. Unavailable evidence yields UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-CHART-001 and CAP-CHART-002 as applicable. Related contracts: CT-CHART-001 and CT-CHART-002. No linear time mapping is assumed across missing sessions, irregular bars, compressed scales or unobserved chart regions.

All measurements must declare coordinate space, units, origin and evidence source. A detection result must distinguish observed facts from estimates. No fabricated candle times, prices, scale values or off-screen range claims. Pixel measurements are not durable anchors.

## 7. Errors and uncertainty

Represent chart target mismatch, stale/low-quality frame, occlusion, ambiguous boundary, unsupported layout, malformed labels, non-finite geometry, inconsistent axes, generation mismatch and cancellation. Preserve evidence and abstain rather than smoothing over contradictions.

## 8. Security and privacy

Image/OCR content is untrusted. Capture only approved regions; minimize retention and redact sensitive account information. Visual content never authorizes actions. No trading or account operations.

## 9. State, concurrency and lifecycle

Publish immutable snapshots. Scope state to chart identity and generation. Serialize updates per target or prove concurrency correctness. Invalidate cached observations on resize, DPI, layout, axis, symbol/timeframe, zoom, scroll or window changes as relevant. Bound image memory and release resources on cancellation/shutdown.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-CHART-001/002 and G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-VERIFY, G-LIFECYCLE; Advanced Market Structure PH-01 only where chart geometry supports visible analytical anchors. Section 41 coverage must be mapped centrally, not presumed from this file.

## 11. Required tests

Unit tests for model invariants and recognition edge cases; property-based tests for geometry bounds; contract tests for CT-CHART-001/002; integration tests on supported real MT5 layouts; adversarial visual fixtures for occlusion, multiple charts, panels, indicators, DPI and scaling; freshness and invalidation tests; negative tests proving UNKNOWN on ambiguity. No hidden skips, xfails or weakened assertions.

## 12. Acceptance evidence

Store exact commit/build/configuration, OS/MT5/display versions, chart identity, screenshot hashes, fixture provenance, test command/output, observed-versus-expected result and independent verifier. Mocks and synthetic screenshots cannot prove target runtime recognition. Performance/accuracy thresholds remain OPEN pending approved corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from Pillow (image geometry), Pydantic (validated models), pytest (fixture and regression design), CPython (explicit state semantics) and OpenTelemetry Python (provenance). References are a quality rubric, not a claim of ranking or feature parity.
