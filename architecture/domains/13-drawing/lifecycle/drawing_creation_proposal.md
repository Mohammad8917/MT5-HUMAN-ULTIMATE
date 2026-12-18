# Drawing creation proposal

**Specification ID:** DRAW-LIFE-001  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define the evidence-backed proposal contract for creating a managed chart drawing using a verified native tool.

## 2. Non-responsibilities

No native tool/indicator catalog or parameter ownership (12-analysis-tools); no chart geometry/viewport ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no raw mouse/keyboard execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 10-market-structure, 11-intelligence, 12-analysis-tools, 05-interaction, 14-safety, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 12-analysis-tools supplies verified tool metadata; 08-chart supplies current geometry; 05-interaction executes approved UI actions; 14-safety owns authorization.

## 4. Allowed and forbidden dependencies

Allowed: accepted analysis proposals/evidence from 10/11, chart identity/geometry from 08-chart, verified tool metadata from 12-analysis-tools, fresh observations from 06-observation, shared contracts from 03-contracts and approval/execution/verification contracts from 05/14. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, unverified tools, implicit ownership assumptions, direct database access and mutable global drawing state.

## 5. Inputs and outputs

Inputs: analysis/objective reference, verified tool catalog entry, chart identity/symbol/timeframe, current geometry generation, source evidence hashes, existing drawing state, ownership proof and approval/execution result where relevant. Outputs: immutable proposal or lifecycle decision with stable drawing ID, exact anchors, style/timeframe visibility, expected postconditions, ownership state, expiry/invalidation, evidence and abstention reasons. Missing proof yields NO_PROPOSAL/UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-TOOLS-003; CAP-INT-001/002; CT-DRAW-001; CT-TOOLS-003; CT-INT-001/003. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003 for Interaction-owned verification. Normative sources: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Proposal is not authorization; no create action before human confirmation, verified tool and current geometry.

Ownership states are SYSTEM_OWNED, USER_OWNED and UNKNOWN. Only SYSTEM_OWNED may be modified/removed, and only with current evidence and human approval. USER_OWNED and UNKNOWN are immutable. A proposal is not authorization. Every state-changing action requires explicit human confirmation, allowlisted UI action, fresh precondition validation and fresh post-action evidence. No blind retry or toggle. Geometry and pixel mappings must match current chart generation.

## 7. Errors and uncertainty

Represent ambiguous identity, unknown ownership, stale evidence, invalid chart generation, unsupported tool, invalid anchor, duplicate conflict, user-object collision, missing approval, timeout, partial completion and failed postcondition. Preserve exact blocker and stop dependent work.

## 8. Security and privacy

Treat chart pixels/OCR as untrusted. Minimize retained screenshots and redact account/personal information. Never alter user-owned or unknown objects. No order/account-changing action or trading recommendation.

## 9. State, concurrency and lifecycle

Drawing records are immutable snapshots with explicit lifecycle transitions and revision lineage. Per-chart object changes are serialized or proven race-safe. Every record binds to chart identity, symbol/timeframe, geometry generation and source analysis. Cancellation/timeout leaves explicit UNKNOWN/FAILED state. No hidden global mutable registry.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001/002 and CAP-DATA-001 where applicable; related CT-DRAW-001, CT-CHART-002, CT-INT-001/003 and CT-VAL-001; gates G-OWNERSHIP, G-AUTH, G-FRESHNESS, G-VERIFY, G-PROVENANCE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for identity/anchor/lifecycle invariants; contract tests for CT-DRAW-001; ownership negative tests for USER_OWNED/UNKNOWN immutability; target integration tests with real MT5 chart objects; stale geometry/generation invalidation; unsupported-tool denial; duplicate/overlap; approval denial; timeout/cancellation/partial completion; fresh before/after capture and postcondition verification; prohibited order action unreachable; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, chart identity, drawing ID/kind/anchors, ownership proof, source analysis/tool metadata versions, before/after screenshot hashes, approval reference, exact commands/output, expected/actual state and independent reviewer. Mocks prove only bounded state logic; real UI evidence is mandatory for target claims. Thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit lifecycle semantics), Pydantic (typed immutable contracts), pytest (negative/fault tests), SQLAlchemy (audit discipline where relevant) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
