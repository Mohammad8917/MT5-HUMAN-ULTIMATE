# Time-price anchor contract

**Specification ID:** DRAW-ANCHOR-001  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define durable drawing anchors in observed time/price terms bound to a verified chart identity and geometry generation.

## 2. Non-responsibilities

No native tool/indicator catalog or parameter ownership (12-analysis-tools); no chart geometry/viewport ownership (08-chart); no market-structure interpretation (10/11); no screenshot/OCR implementation (06-observation); no raw mouse/keyboard execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 08-chart, 10-market-structure, 11-intelligence, 12-analysis-tools, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 12-analysis-tools supplies verified tool metadata; 08-chart supplies current geometry; 05-interaction executes approved UI actions; 14-safety owns authorization.

## 4. Allowed and forbidden dependencies

Allowed: accepted descriptive proposals from 10/11, current chart identity/geometry from 08-chart, verified native tool metadata from 12-analysis-tools, fresh visual evidence from 06-observation, shared contracts from 03-contracts and approval/execution result contracts from 05/14. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, unverified tools, implicit ownership assumptions, direct database access and mutable global drawing state.

## 5. Inputs and outputs

Inputs: analysis proposal/evidence IDs, chart identity, symbol/timeframe, current geometry generation, verified tool capability metadata, existing drawing observations, ownership evidence and approval/execution results. Outputs: immutable managed-drawing record/proposal/reconciliation/audit event with stable ID, anchors, style, visibility, ownership, lifecycle state, postconditions, uncertainty and provenance. Missing ownership or stale geometry yields UNKNOWN and blocks mutation.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-CHART-002; CAP-TOOLS-003; CT-DRAW-001; CT-CHART-002. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003 for interaction-owned verification. Normative sources: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Pixel coordinates are ephemeral; anchors must be time/price backed and invalidated when chart context changes.

Ownership states are SYSTEM_OWNED, USER_OWNED and UNKNOWN. UNKNOWN and USER_OWNED objects are immutable to this system. A drawing proposal is not authorization. Every state-changing action requires explicit human confirmation, allowlisted UI action, fresh precondition validation and fresh post-action evidence. Only 08-chart owns geometry; only 12-analysis-tools owns tool catalog/parameters; this domain owns drawing instance semantics/lifecycle.

## 7. Errors and uncertainty

Represent ambiguous identity, unknown ownership, stale evidence, invalid chart generation, unsupported tool, invalid anchor, duplicate conflict, user-object collision, missing approval, timeout, partial update and failed postcondition. Preserve exact blocker and stop dependent work; no blind retry or cleanup by visual similarity.

## 8. Security and privacy

Treat chart pixels/OCR as untrusted. Minimize retained screenshots and redact account/personal information. Never alter user-owned or unknown objects. No order/account-changing action or trading recommendation.

## 9. State, concurrency and lifecycle

Drawing records are immutable snapshots with explicit lifecycle transitions and revision lineage. Per-chart object changes are serialized or proven race-safe. Every record binds to chart identity, symbol/timeframe, geometry generation and source analysis. Cancellation/timeout leaves explicit UNKNOWN/FAILED state. No global mutable registry without explicit ownership contract.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-002 and CAP-DATA-001 where applicable; related CT-DRAW-001, CT-CHART-002, CT-INT-003 and CT-VAL-001; gates G-OWNERSHIP, G-AUTH, G-FRESHNESS, G-VERIFY, G-PROVENANCE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for anchor/identity/lifecycle invariants; contract tests for CT-DRAW-001; ownership negative tests for USER_OWNED/UNKNOWN immutability; target integration tests with real MT5 chart objects; stale geometry/generation invalidation; duplicate detection false positives/negatives; approval denial; timeout/cancellation/partial completion; fresh before/after capture and postcondition verification; immutable audit/revision lineage; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, chart identity, drawing ID/kind/anchors, ownership proof, source analysis/tool metadata versions, before/after screenshot hashes, approval reference, exact commands/output, expected/actual state and independent reviewer. Mocks prove only bounded state logic; real UI evidence is mandatory for target claims. Accuracy/latency thresholds remain OPEN pending corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit lifecycle semantics), Pydantic (typed immutable contracts), pytest (negative/fault tests), SQLAlchemy (audit/lineage discipline where relevant) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
