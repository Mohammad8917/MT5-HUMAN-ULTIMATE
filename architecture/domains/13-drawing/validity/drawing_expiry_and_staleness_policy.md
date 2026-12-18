# Drawing expiry and staleness policy

**Specification ID:** DRAW-VALID-001  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define when a managed drawing becomes stale or expired relative to source analysis, evidence freshness and chart context.

## 2. Non-responsibilities

No native tool/indicator catalog ownership (12-analysis-tools); no chart geometry/viewport ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no raw mouse/keyboard execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 06-observation, 08-chart, 10-market-structure, 11-intelligence, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 08-chart owns geometry, 10-market-structure owns rule semantics, 05-interaction owns UI execution and 14-safety owns authorization.

## 4. Allowed and forbidden dependencies

Allowed: managed drawing identity/ownership records owned here; accepted analysis/evidence from 10/11; chart identity/geometry from 08-chart; fresh observation from 06-observation; verified tool metadata from 12-analysis-tools; shared contracts from 03-contracts and approval/execution/verification contracts from 05/14. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, unverified tools, implicit ownership assumptions, direct database access and mutable global drawing state.

## 5. Inputs and outputs

Inputs: managed drawing ID, source analysis/event and evidence references, chart identity/symbol/timeframe, geometry/viewport generation, ownership evidence, fresh before/after observations and explicit validity rules. Outputs: immutable validity/revalidation/postcondition result with current state, affected anchors, reason codes, required next step, provenance and uncertainty. Missing evidence yields UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-INTEL-002/003; CAP-OBS-002; CT-DRAW-001. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003 for Interaction-owned verification. Normative sources: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Elapsed time alone cannot prove a drawing invalid; expiry rules must be explicit, evidence-backed and versioned.

Keep ownership, presence, validity, visibility and verification as separate state dimensions. USER_OWNED/UNKNOWN objects are immutable. SYSTEM_OWNED status alone is not sufficient for action; current validity, geometry, approval and postcondition gates also apply. No blind retry or auto-cleanup. Any pixel anchor is generation-bound; durable time/price anchors require current validated chart mapping. UNKNOWN is never SUCCESS.

## 7. Errors and uncertainty

Represent stale/missing source analysis, chart identity mismatch, geometry generation mismatch, invalid anchor, unknown ownership, missing approval, low-quality frame, occlusion, ambiguous visual state, timeout and failed postcondition. Preserve exact reasons and stop dependent work.

## 8. Security and privacy

Treat screenshots/OCR as untrusted. Minimize retained images and redact account/personal information. Never alter user-owned or unknown objects. No order/account-changing action or trading recommendation.

## 9. State, concurrency and lifecycle

Validity records are immutable and versioned. Every evaluation binds to exact drawing ID, chart identity, source analysis, rule version and evidence generation. Concurrent revalidation cannot mix generations. New evidence creates superseding state. Cancellation/timeout leaves explicit UNKNOWN/FAILED state; resource cleanup is deterministic.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-002 and CAP-DATA-001 where applicable; related CT-DRAW-001, CT-CHART-002, CT-INT-003 and CT-VAL-001; gates G-OWNERSHIP, G-FRESHNESS, G-VERIFY, G-PROVENANCE, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/property tests for validity transitions; contract tests for CT-DRAW-001; target integration with actual MT5 chart objects; stale source analysis and chart/geometry generation changes; identity/ownership ambiguity; evidence freshness and occlusion; user-owned/UNKNOWN protection; timeout/cancellation/partial completion; fresh before/after capture and postcondition verification; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, chart/drawing identity, source analysis/rule versions, ownership proof, before/after screenshot hashes and timestamps, geometry generation, approval reference, exact commands/output, expected/actual validity/postcondition and independent reviewer. Mocks prove only state logic; real target evidence is mandatory. Thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state transitions), Pydantic (typed validity records), pytest (fault/negative tests), Pillow (visual evidence) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
