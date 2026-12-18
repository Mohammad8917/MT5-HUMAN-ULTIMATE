# Timeframe Visibility Policy

**Specification ID:** DRAW-VIS-001  
**Domain owner:** 13-drawing (Managed Drawing Semantics and Lifecycle)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## 1. Single responsibility

Define the visibility scope of each managed drawing across symbol/timeframe chart contexts, including always-visible, source-timeframe-only and explicitly selected multi-timeframe display policies where supported by verified native tool behavior.

## 2. Non-responsibilities

No native tool/indicator catalog ownership (12-analysis-tools); no chart identity/geometry ownership (08-chart); no market interpretation (10/11); no screenshot/OCR implementation (06-observation); no UI execution or authorization (05-interaction/14-safety). No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## 3. Owner and consumers

Owner: 13-drawing. Allowed consumers: 08-chart, 10-market-structure, 11-intelligence, 12-analysis-tools, 17-presentation and 18-validation through public contracts only. No private cross-domain imports or dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: managed drawing identity/ownership records owned here; source timeframe and analysis references from 10/11; chart identity and active timeframe from 08-chart; verified visibility capabilities from 12-analysis-tools; shared contracts from 03-contracts and presentation metadata from 17. Forbidden: direct UI/OS calls, direct MT5 APIs, assuming every tool supports timeframe visibility, private imports and mutable global visibility state.

## 5. Inputs and outputs

Inputs: managed drawing ID, source symbol/timeframe, target chart/timeframe, verified tool visibility capabilities, ownership, style/palette version, chart identity and current evidence. Outputs: immutable visibility policy and expected state with scope, rule version, supported/unsupported disposition, rationale, evidence and abstention reasons.

## 6. Contract and invariants

Capabilities: CAP-DRAW-001 and CAP-TOOLS-003. Related contract: CT-DRAW-001. Normative sources: Engineering Constitution 2026 §§31, 33 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay requirements. Visibility is distinct from timeframe color, semantic meaning, object ownership and analytical validity. A drawing must not appear on an unrelated symbol/timeframe unless its approved policy explicitly allows it and the native tool's behavior is verified on the target build. Unsupported visibility controls yield an explicit limitation, not a guessed fallback. USER_OWNED/UNKNOWN objects are never altered.

## 7. Errors and uncertainty

Represent unsupported native visibility capability, unknown source timeframe, symbol mismatch, ambiguous chart identity, stale geometry, missing ownership proof, conflicting visibility policy and failed postcondition. Preserve exact reasons and stop dependent changes.

## 8. Security and privacy

Treat chart state and UI labels as untrusted. Minimize retained screenshots and redact account/personal information. No visibility decision authorizes UI execution; human confirmation remains required for sensitive permitted changes.

## 9. State, concurrency and lifecycle

Visibility policy is immutable/versioned and bound to drawing ID, symbol, source timeframe, target timeframe and tool capability version. Chart/timeframe changes trigger revalidation. Concurrent updates are serialized per managed object. Persistence is delegated through approved contracts; cancellation is explicit.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DRAW-001, CAP-TOOLS-003 and CAP-VAL-001 where applicable; related CT-DRAW-001 and CT-TOOLS-003; gates G-OWNERSHIP, G-FRESHNESS, G-VERIFY and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for visibility policy resolution; contract tests for CT-DRAW-001; actual target MT5 build tests for supported native timeframe visibility; symbol/timeframe mismatch; unsupported tool; user-owned/UNKNOWN protection; chart tab/timeframe changes; stale evidence and geometry; human approval and fresh postcondition verification; independent Validation review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, chart/drawing identity, source/target timeframe, native capability evidence, policy version, before/after screenshot hashes, approval reference, exact commands/output and independent reviewer. Mocks cannot prove native visibility behavior; actual target evidence is mandatory. Thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit policy semantics), Pydantic (typed visibility records), pytest (contract/regression tests), and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
