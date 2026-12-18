# Safe system drawing removal gate

**Specification ID:** DRAW-LIFE-008  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define mandatory authorization, ownership and postcondition gates before removal of any system-managed drawing.

## 2. Non-responsibilities

No native tool/indicator catalog or parameter ownership (12-analysis-tools); no chart geometry/viewport ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no raw mouse/keyboard execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 05-interaction, 06-observation, 14-safety, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 12-analysis-tools supplies verified tool metadata; 08-chart supplies current geometry; 05-interaction executes approved UI actions; 14-safety owns authorization.

## 4. Allowed and forbidden dependencies

Allowed: drawing identity/ownership records owned here; accepted analysis/evidence from 10/11; chart identity/geometry from 08-chart; verified native tool metadata from 12-analysis-tools; fresh visual evidence from 06-observation; shared contracts from 03-contracts and approval/execution/verification contracts from 05/14. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, unverified tools, implicit ownership assumptions, direct database access and mutable global drawing state.

## 5. Inputs and outputs

Inputs: managed drawing ID and observed state, source analysis/evidence, chart identity/symbol/timeframe, geometry generation, verified tool metadata, ownership evidence, freshness, human approval and interaction outcome where applicable. Outputs: immutable lifecycle policy decision/proposal, required gates, revision/ownership state, expected postconditions, audit lineage and exact abstention/denial reasons. Missing proof yields DENIED/UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-INT-001/002; CT-DRAW-001; CT-INT-001/003. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003 for Interaction-owned verification. Normative sources: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Removal is denied unless ownership is proven SYSTEM_OWNED, approval is current and fresh verification is available.

Ownership states are SYSTEM_OWNED, USER_OWNED and UNKNOWN. Only SYSTEM_OWNED can be changed or removed, and only with current proof and human confirmation. USER_OWNED/UNKNOWN are immutable. Never infer ownership from visual similarity, name, color, position or shape alone. Every state-changing action requires allowlisted UI action and fresh post-action evidence. No blind retry or cleanup. Preserve history through immutable revisions.

## 7. Errors and uncertainty

Represent ambiguous identity, insufficient ownership proof, stale evidence, invalid chart generation, unsupported tool, user-object collision, missing approval, timeout, partial completion, audit gap and failed postcondition. Default to DENY/ABSTAIN and stop dependent work.

## 8. Security and privacy

Treat visual evidence and labels as untrusted. Minimize retention and redact account/personal information. Never alter user-owned or unknown objects. No order/account-changing action or trading recommendation.

## 9. State, concurrency and lifecycle

Ownership and lifecycle records are immutable and versioned. Per-chart drawing mutations are serialized or proven race-safe. Every operation binds to exact drawing ID, chart identity and geometry generation. Cancellation leaves explicit UNKNOWN/FAILED state. No hidden global ownership registry.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001/002 and CAP-DATA-001 where applicable; related CT-DRAW-001, CT-CHART-002 and CT-INT-001/003; gates G-OWNERSHIP, G-AUTH, G-FRESHNESS, G-VERIFY, G-PROVENANCE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/property tests for ownership/lifecycle state; contract tests for CT-DRAW-001; adversarial ownership fixtures; tests proving UNKNOWN/USER_OWNED cannot be mutated/deleted; stale geometry and source analysis; target integration with real MT5 objects; human approval denial/expiry; timeout/cancellation/partial completion; audit/revision integrity; fresh postcondition capture; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, drawing ID/kind, chart identity, ownership proof and provenance, source analysis/tool versions, before/after screenshot hashes, approval reference, exact commands/output, expected/actual state and independent reviewer. Mocks cannot prove real object ownership or UI behavior. Thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state transitions), Pydantic (typed ownership records), pytest (negative/fault tests), SQLAlchemy (audit lineage where relevant) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
