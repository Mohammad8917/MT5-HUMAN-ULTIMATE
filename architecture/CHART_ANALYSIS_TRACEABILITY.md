# Chart and Analysis Domains — Requirement Traceability

**Status:** ARCHITECTURE TRACEABILITY — OWNERSHIP ALIGNED IN DOCUMENTATION — NOT IMPLEMENTED.

**Scope:** This document maps the chart-related requirements to the approved 16-domain architecture. It does not amend the normative requirements, authorize implementation, or claim acceptance.

## 1. Normative sources

The following documents are the controlling source set on this branch:

1. [Engineering Constitution 2026](../docs/ENGINEERING_CONSTITUTION_2026.md) — especially §§16.5–16.6, 17.2, 22–24, 31–34, 40 and 41.
2. [Advanced Market Structure and Multi-Timeframe Acceptance PH-01](../docs/requirements/ADVANCED_MARKET_STRUCTURE_AND_MULTI_TIMEFRAME_ACCEPTANCE_PH01.md).
3. [Capability Acceptance Matrix PH-01](../docs/requirements/CAPABILITY_ACCEPTANCE_MATRIX_PH01.md).

The constitution is the primary engineering baseline. The two PH-01 documents provide the detailed Level 4 acceptance assertions, contracts, evidence and validation requirements. A domain README or this mapping cannot weaken or replace them.

## 2. Domain responsibility map

| Architecture domain | Responsibility boundary | Primary requirement links | Explicit exclusions |
|---|---|---|---|
| `08-chart` | Chart identity and region; symbol/timeframe state; viewport; chart geometry; scale; coordinate spaces/transforms; invalidation after viewport changes. | CAP-CHART-001, CAP-CHART-002; foundational chart identity/region/coordinate/navigation CAPs; Constitution §§17.2, 24.2 and 31. | Market interpretation, tool catalog ownership, drawing-object lifecycle, direct OS input. |
| `10-market-structure` | Versioned descriptive rulebook for confirmed/provisional swings, trend/structural state, BOS/CHoCH, visible liquidity references and sweeps, candidate OB/FVG, dealing range and Premium/Discount anchors. | CAP-INTEL-002; Constitution §§32 and 41.2; Advanced PH-01 market-structure requirements. | Chart geometry, native tool availability, UI execution, trade recommendations or claims about resting orders. |
| `11-intelligence` | Cross-timeframe synthesis, evidence confluence/correlation, conflict representation, alternative interpretations, confidence components and abstention. Consumes structured outputs from market-structure analysis. | CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004; Constitution §41.5; Advanced PH-01 MTF/confluence requirements. | MT5 UI mechanics, direct drawing, native catalog internals, order execution. |
| `12-analysis-tools` | Actual-build inventory and versioning of native MT5 drawing/analysis tools and indicators; capability/parameter metadata; suitability constraints and minimum-sufficient selection; verified Volume/tick-volume, Volume Profile and VWAP availability/disposition. | CAP-TOOLS-001, CAP-TOOLS-002, CAP-IND-001, CAP-ANALYTICS-001; Constitution §§31.1, 31.4–31.5 and 41.2. | Drawing-object identity/ownership and lifecycle, chart coordinate transforms, market-structure interpretation, raw mouse/keyboard execution, unverified or guessed availability. |
| `13-drawing` | Drawing-object semantics and lifecycle: stable identity/ownership, anchors, styles, timeframe visibility, duplicate/clutter handling, monitoring, correction/removal proposals and visual postconditions. Uses chart geometry and verified tool metadata. | CAP-DRAW-001; drawing/overlay portions of CAP-TOOLS-003; Constitution §§31.2–31.3, 33–34 and 41.2. | Tool catalog ownership, chart geometry ownership, authorization or direct UI input; never mutate user/unknown objects. |

### 2.1 Important distinction: market structure vs intelligence

`10-market-structure` is the specialized rulebook and event/zone interpretation boundary. It does not own the complete Level 4 intelligence workflow.

`11-intelligence` owns synthesis across timeframes, correlated evidence, conflicts, alternatives and abstention. CAP-INTEL-003 and CAP-INTEL-004 therefore remain intelligence-level capabilities; they must not be incorrectly assigned solely to `10-market-structure`.

### 2.2 Cross-domain capability: advanced overlays

CAP-TOOLS-003 is not the exclusive responsibility of one domain. It requires:
- `10-market-structure` / `11-intelligence`: accepted evidence and descriptive overlay proposals;
- `08-chart`: current chart identity, geometry and valid time/price anchors;
- `12-analysis-tools`: verified native tool catalog and capability constraints;
- `13-drawing`: drawing-object identity, lifecycle, style, visibility and ownership protection;
- `05-interaction` and `14-safety`: authorized visual action and human confirmation;
- `06-observation` and `15-persistence`: fresh visual evidence, provenance and required records;
- `16-application`: workflow orchestration only.

A proposal is not authorization. State-changing actions require the approved human-confirmation path and fresh post-action verification.

## 3. Ownership decision — aligned in normative documents

The ownership split is explicit and consistent across the Engineering Constitution, PH-01 Capability Acceptance Matrix and Level 4 specification:

- `08-chart` / `feature/chart-engine`: chart identity, viewport, geometry, coordinate transforms and invalidation.
- `10-market-structure` / `feature/intelligence`: versioned market-structure rules and descriptive event/zone semantics.
- `11-intelligence` / `feature/intelligence`: independent timeframe analysis and synthesis, correlation-aware confluence, conflict, alternatives and abstention.
- `12-analysis-tools` / `feature/analysis-tools`: actual-build native tool/indicator catalog, parameters, constraints, suitability and availability disposition.
- `13-drawing` / `feature/drawing`: drawing-object identity/ownership, anchors/styles, overlay and object lifecycle, duplicate handling and user-object protection.
- `05-interaction` / `feature/mt5-interaction`: authorized UI execution and fresh post-action verification.
- `14-safety`: policy, human confirmation and prohibited-action enforcement.

### 3.1 CAP ownership

- CAP-TOOLS-001, CAP-TOOLS-002, CAP-IND-001 and CAP-ANALYTICS-001 are owned by `feature/analysis-tools`.
- CAP-DRAW-001 and CAP-TOOLS-003 are owned by `feature/drawing`; CAP-TOOLS-003 remains a cross-domain capability and consumes accepted analysis, verified native-tool metadata and current chart geometry.
- CAP-INTEL-002/003/004 remain owned by `feature/intelligence`.
- UI execution and post-action verification remain owned by `feature/mt5-interaction`; neither Analysis Tools nor Drawing may depend on Interaction internals or acquire execution authority.

### 3.2 Contract boundaries

- `CT-DRAW-001` is the Drawing-owned reconciliation contract for managed object identity, ownership evidence and lifecycle state.
- Analysis Tools publishes verified catalog, parameter and suitability metadata; it does not own or mutate drawing instances.
- Chart Engine publishes current chart identity and geometry; it does not own drawing lifecycle.
- Interaction performs only explicitly authorized UI actions and reports verified postconditions through approved contracts.
- Unknown ownership is immutable: objects in `UNKNOWN` state must never be modified or deleted.

This is a documentation-level ownership decision. It does not create code, contracts, packages, branches or runtime capability by itself; implementation remains subject to approved schemas, architecture tests, human confirmation and target-runtime acceptance.

## 4. Mandatory evidence and safety constraints

- Tool inventory must come from the actual supported MT5 build, including version/locale and captured UI evidence. Do not hard-code an assumed complete tool count.
- Each tool/indicator needs evidenced identity, parameters, constraints, availability disposition and observable postconditions. Unknown tools or parameters are not executable.
- Indicator selection is descriptive and minimum-sufficient; adding every indicator or selecting by buy/sell signals is prohibited.
- Volume must distinguish tick volume from real traded volume. Volume Profile/volume-at-price and VWAP require verified source/calculation semantics and actual-build evidence. No fabricated volume-at-price or assumed native availability.
- Drawing anchors must be bound to current chart geometry and time/price. Symbol/timeframe, zoom, scroll, resize, DPI, window or layout changes invalidate affected pixel mappings.
- System ownership must be provable. Visual similarity is not ownership. User-created, unknown or ambiguously identified objects must never be modified or deleted.
- Every state-changing visual action requires authorization under the safety policy and a fresh capture proving the postcondition. UNKNOWN is not SUCCESS.
- Only visible MT5 evidence is admissible for the current analysis scope. No hidden candles, external market feeds, MT5 Python API, MQL5 bridge, unapproved custom EX5, scripts, EAs or third-party indicators.
- Automated order execution remains disabled; order/account actions and trading recommendations remain prohibited.

## 5. Acceptance and coverage rules

The following specialized capabilities remain independently mandatory for final Level 4 acceptance:
- CAP-INTEL-002 — market structure and rule-based zones;
- CAP-INTEL-003 — multi-timeframe analysis and synthesis;
- CAP-INTEL-004 — evidence confluence, conflict and alternative interpretations;
- CAP-TOOLS-003 — advanced native chart overlays;
- CAP-ANALYTICS-001 — verified volume and auction-context disposition.

Passing foundational CAPs does not substitute for passing these specialized CAPs. Numeric thresholds remain OPEN until a representative corpus, measurement method, sample rationale and independent approval exist.

This file is a focused chart/analysis traceability map. It does **not** claim that all 41 constitution sections have been mapped, implemented or accepted. Full requirement-to-contract-to-code-to-test traceability remains governed by Constitution §40.6 and the PH-01 matrix.

## 6. Change control

- Normative source documents were aligned with this ownership decision on the architecture branch; their main-branch copies remain unchanged until an explicitly approved PR is merged.
- No code, package, new dependency, MT5 action, installer or Android artifact is created by this document.
- No implementation or release readiness is implied.
- Any ownership change requires an explicit decision, a reviewed ADR, synchronized normative documents and corresponding acceptance/architecture tests.
