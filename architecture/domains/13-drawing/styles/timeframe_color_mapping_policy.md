# Timeframe color mapping policy

**Specification ID:** DRAW-STYLE-003  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define deterministic, versioned color mapping that distinguishes timeframe identity while preserving separate bullish/bearish semantics.

## 2. Non-responsibilities

No native tool/indicator catalog ownership (12-analysis-tools); no chart geometry ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no UI execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 08-chart, 10-market-structure, 11-intelligence, 17-presentation, 18-validation. Public immutable, versioned style contracts only. No private cross-domain imports or dependency cycles. 12-analysis-tools supplies tool style capabilities; 17-presentation renders approved tokens; 08-chart supplies chart/theme context.

## 4. Allowed and forbidden dependencies

Allowed: managed drawing semantic/style records owned here; verified tool style metadata from 12-analysis-tools; chart/theme context from 08-chart; descriptive event types from 10/11; shared contracts from 03-contracts and presentation contracts from 17. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, hard-coded unversioned palette assumptions, mutable global style state and direct persistence access.

## 5. Inputs and outputs

Inputs: semantic drawing type, timeframe identity, style token/palette version, target theme/contrast context, supported native style capabilities and ownership state. Outputs: immutable style assignment or policy decision with semantic token, timeframe token, visual attributes, accessibility/contrast assessment, version, provenance and fallback/abstention reason.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-TOOLS-003; CT-DRAW-001. Related contract: CT-DRAW-001. Normative sources: Engineering Constitution 2026 §§31, 33 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 presentation/overlay requirements. Timeframe color and semantic direction must never be conflated; mapping must remain deterministic across themes.

Separate at least three axes: semantic object/event type, timeframe identity and directional/qualitative meaning. These must not be encoded in one color channel. Provide non-color cues (shape, line pattern, label or explicit metadata) for accessibility and theme changes. Palette entries are stable/versioned; changes require compatibility review and visual regression evidence. Only SYSTEM_OWNED drawings may receive automated style updates; USER_OWNED/UNKNOWN remain untouched.

## 7. Errors and uncertainty

Represent unsupported theme, insufficient contrast, missing timeframe token, semantic collision, unknown native style capability, stale palette version, user-owned style and inaccessible rendering. Never silently map unknown semantics to a misleading color.

## 8. Security and privacy

Treat chart/theme observations as untrusted. Minimize retained screenshots and redact account/personal information. No style decision authorizes UI changes; human confirmation remains required for sensitive visual actions.

## 9. State, concurrency and lifecycle

Style tokens/palettes are immutable and versioned. Assignments bind to drawing ID, chart identity, timeframe and geometry generation. Theme or palette version changes require revalidation. Concurrent updates are serialized per managed object. Persistence is delegated to 15-persistence through approved contracts; no direct DB access.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003 and CAP-DATA-001 where applicable; related CT-DRAW-001 and CT-VAL-001; gates G-OWNERSHIP, G-FRESHNESS, G-VERIFY, G-PRIVACY and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/property tests for token separation and deterministic mapping; contract tests for style schema/version; real MT5 theme/locale/DPI visual regression; color-contrast and non-color distinguishability; palette migration; unknown timeframe/semantic; USER_OWNED/UNKNOWN immutability; supported/unsupported native style capability; independent Validation review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build/theme/DPI, chart identity, drawing IDs and ownership proof, semantic/timeframe tokens, palette version, before/after screenshot hashes, exact commands/output and independent reviewer. Mocks cannot prove visual accessibility; actual target screenshots are mandatory. Contrast/legibility thresholds remain OPEN pending approved visual corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed style contracts), pytest (visual/contract regression), Pillow (image evidence) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
