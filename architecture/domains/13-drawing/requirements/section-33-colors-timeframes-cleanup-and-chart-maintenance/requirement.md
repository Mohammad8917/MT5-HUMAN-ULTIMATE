# Section 33 colors, timeframes, cleanup and chart maintenance requirement

**Specification ID:** DRAW-REQ-033  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Trace Section 33 requirements for semantic styling, timeframe mapping, clutter/cleanup and safe chart maintenance to owned contracts and tests.

## 2. Non-responsibilities

No native tool/indicator catalog or parameter ownership (12-analysis-tools); no chart geometry/viewport ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no raw mouse/keyboard execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 08-chart, 12-analysis-tools, 05-interaction, 14-safety, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 12-analysis-tools supplies tool metadata; 08-chart supplies geometry; 05-interaction executes approved UI actions; 14-safety owns authorization.

## 4. Allowed and forbidden dependencies

Allowed: managed drawing identity/ownership records owned here; accepted analysis/evidence from 10/11; chart identity/geometry from 08-chart; verified native tool metadata from 12-analysis-tools; fresh observations from 06-observation; shared contracts from 03-contracts and approval/execution/verification contracts from 05/14. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, unverified tools, implicit ownership assumptions, direct database access and mutable global drawing state.

## 5. Inputs and outputs

Inputs: observed drawing instances, stable managed IDs, chart identity/symbol/timeframe, geometry generation, source analysis/tool metadata, ownership evidence, theme/display properties and fresh evidence hashes. Outputs: immutable reconciliation/style/readability/requirement result with exact object IDs, state differences, permitted actions or abstention, evidence and postconditions. Unknown ownership or stale geometry blocks mutation.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-TOOLS-003; CAP-INT-002; CT-DRAW-001; CT-INT-003. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003 for Interaction-owned verification. Normative sources: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Cleanup must protect USER_OWNED/UNKNOWN objects and require fresh evidence, ownership proof and human confirmation.

Ownership states are SYSTEM_OWNED, USER_OWNED and UNKNOWN. USER_OWNED and UNKNOWN are immutable. Reconciliation reports discrepancies; it does not automatically repair them. Any state-changing operation requires proven SYSTEM_OWNED identity, current chart geometry, explicit human confirmation, allowlisted UI action and fresh post-action evidence. Style semantics must distinguish timeframe identity from analytical meaning (e.g. bullish/bearish); do not rely on color alone. A drawing proposal is not authorization.

## 7. Errors and uncertainty

Represent ambiguous ownership, stale evidence, invalid chart generation, theme/contrast failure, duplicate ambiguity, clutter threshold uncertainty, unsupported style, missing approval and failed postcondition. Preserve exact reasons and stop dependent work.

## 8. Security and privacy

Treat pixels/OCR as untrusted. Minimize retained screenshots and redact account/personal information. Never alter user-owned or unknown objects. No order/account-changing action or trading recommendation.

## 9. State, concurrency and lifecycle

Drawing/style/reconciliation records are immutable and versioned. Per-chart changes are serialized or proven race-safe. Every result binds to chart identity, geometry generation and source analysis. Theme/layout changes invalidate relevant style/readability assessments. Cancellation/timeout leaves explicit UNKNOWN/FAILED state.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001/002 and CAP-VAL-001 as applicable; related CT-DRAW-001, CT-CHART-002, CT-INT-001/003 and CT-VAL-001; gates G-OWNERSHIP, G-AUTH, G-FRESHNESS, G-VERIFY, G-PRIVACY and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for style/ownership/reconciliation invariants; contract tests for CT-DRAW-001; target integration with real MT5 objects and themes; adversarial USER_OWNED/UNKNOWN objects; duplicate/overlap false positives; theme/light-dark contrast, DPI and timeframe style; clutter/visibility boundaries; stale geometry and layout changes; human approval denial; fresh post-action verification; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build/theme/DPI, chart identity, drawing IDs, ownership proof, style token/palette version, before/after screenshot hashes, approval reference, exact commands/output and independent reviewer. Mocks prove only bounded logic; actual target screenshots are mandatory for visual readability/ownership claims. Thresholds remain OPEN pending approved corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed style/ownership models), pytest (negative/visual regression tests), Pillow (image evidence) and OpenTelemetry Python (audit provenance). This is a domain-specific quality rubric, not a global ranking claim.
