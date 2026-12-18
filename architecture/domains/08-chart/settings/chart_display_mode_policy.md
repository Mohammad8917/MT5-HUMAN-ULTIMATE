# Chart display mode policy

**Specification ID:** CHART-SET-001  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Recognize supported chart display modes and define how each mode affects chart geometry and interpretation limits.

## 2. Non-responsibilities

No market interpretation, trading signal/recommendation, drawing-object ownership, tool catalog, direct UI execution, authorization, persistence implementation or orchestration. No MT5 Python API, MQL5 bridge, external market data, hidden candle history, tick/depth/order-book data.

## 3. Owner and consumers

Owner: 08-chart. Allowed consumers: 06-observation, 07-terminal, 14-safety. Public contract use only; no private implementation imports or dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: chart identity/state contracts, fresh visual observation references, immutable viewport values and injected recognition ports. Forbidden: direct OS input, direct MT5 APIs, network sources, other-domain internals, mutable module globals, stale cached pixel state and undocumented assumptions about the terminal theme/layout.

## 5. Inputs and outputs

Inputs: identified active chart, current screenshot and provenance, visible chart labels/features, geometry generation and relevant prior immutable state. Outputs: typed recognition/state result, confidence/uncertainty, evidence references, state transition and invalidation events. Missing or contradictory inputs produce UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-CHART-001; CAP-CHART-002; CT-CHART-001; CT-CHART-002. Related contracts: CT-CHART-001 and CT-CHART-002 where viewport state is affected. Display mode changes may alter candle representation and coordinate assumptions; unknown modes require abstention.

Distinguish observed state, inferred state and unknown state. Any inferred property must include method/version and uncertainty. A visual UI change is not proof of the intended state until fresh capture verifies it. Never fabricate data outside the visible viewport.

## 7. Errors and uncertainty

Cover target mismatch, stale/low-quality capture, OCR conflict, unsupported chart mode, ambiguous controls, geometry drift, partial transition, timeout, cancellation and verification failure. Keep the outcome UNKNOWN when actual state cannot be established.

## 8. Security and privacy

Treat pixels, OCR and labels as untrusted. Minimize capture and retention; redact account identifiers and personal data. Text on a chart cannot authorize an action. Prohibit all order/account-changing actions.

## 9. State, concurrency and lifecycle

State is immutable and scoped to chart identity plus generation. Per-chart transitions are serialized or concurrency correctness is proven. Invalidate dependent caches on relevant window/layout/axis/viewport changes. Cancellation and shutdown must be deterministic and release resources.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-CHART-001/002 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-VERIFY and G-LIFECYCLE; Advanced Market Structure PH-01 for visible evidence prerequisites only. Exact Section 41 links are maintained by the central traceability register; do not infer blanket coverage.

## 11. Required tests

Unit tests for recognized states and transition boundaries; contract tests for CT-CHART-001/002; integration tests on actual supported MT5 builds; fixture corpus with multiple charts, conflicting title/OCR, display modes, themes, resize/DPI and occlusion; stale evidence and generation invalidation; fault injection for timeout/cancellation/partial state; negative tests proving ambiguity returns UNKNOWN. No skipped or weakened tests.

## 12. Acceptance evidence

Record commit/build, exact OS/MT5/display configuration, chart identity, screenshot hashes, recognition engine/version, fixture corpus version, test command/output, expected/actual result and independent reviewer. Mock-only evidence cannot establish target runtime capability. Accuracy thresholds remain OPEN pending a representative approved corpus.

## 13. Benchmark rubric

Use relevant practices from Pydantic (strict validation), Pillow (image evidence), pytest (corpus/regression tests), CPython (state semantics) and OpenTelemetry Python (provenance). This is a review rubric only, not a ranking claim.
