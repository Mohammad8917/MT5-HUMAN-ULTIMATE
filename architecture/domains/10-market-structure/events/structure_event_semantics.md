# Structure event semantics

**Specification ID:** MS-EVENT-001  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define the shared event lifecycle, required fields and temporal semantics for descriptive market-structure events.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 11-intelligence, 13-drawing, 15-persistence, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs are descriptive records, not commands.

## 4. Allowed and forbidden dependencies

Allowed: visible observations and provenance from 09-market-data, chart identity/anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rule configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, other-domain internals, unverified indicators, mutable global rule state and undocumented heuristics.

## 5. Inputs and outputs

Inputs: identified symbol/timeframe, fresh visible observations, source frame hashes, price/time anchors, precision/freshness metadata, prior event/level references and rulebook version. Outputs: immutable descriptive assessment with explicit state, rule version, evidence, uncertainty, invalidation/expiry and any missing prerequisites. Unknown or contradictory inputs yield UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-INTEL-003; CT-INTEL-002; CT-INTEL-003. Normative semantics are defined by the Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. Events must distinguish observation, derivation and interpretation, and carry rule version and evidence provenance.

Every derived claim must identify whether it is directly observed, rule-derived or interpreted. Do not use future candles for past confirmation. Do not treat a candidate as confirmed. Distinguish a visual price reference from actual resting liquidity or institutional intent. Preserve timeframe and chart identity on every event.

## 7. Errors and uncertainty

Represent stale/mismatched evidence, missing reference, insufficient candles, unreadable axis, precision ambiguity, contradictory event state, invalidated geometry, unsupported timeframe and rule-version mismatch. Preserve reasons and alternatives; no silent fallback.

## 8. Security and privacy

Visual content is untrusted. Minimize retained evidence and exclude unrelated account/personal UI data. No action authorization or trading recommendation may be derived from an assessment.

## 9. State, concurrency and lifecycle

Rulebook versions are immutable within an analysis run. Published events/assessments are immutable; updates supersede previous versions with lineage. Per-symbol/timeframe evaluation must be generation-safe. No shared mutable rule state or unbounded event cache.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003 and relevant CAP-OBS-002/CAP-DATA-001 prerequisites; gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Related contracts: CT-INTEL-002, CT-INTEL-003 and CT-DATA-001. Exact 41-section mapping remains a central-register task.

## 11. Required tests

Unit and property tests for state transitions, ordering and boundary conditions; contract tests for event schemas; integration tests with visible MT5 evidence; positive/negative/boundary fixtures; stale and mismatched chart generations; missing/ambiguous price-time anchors; rule-version changes; invalidation and expiry; deterministic replay; independent corpus review. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source evidence hashes, rulebook version, labeled fixture corpus, exact commands/output, expected/actual assessment and independent Validation review. Mocks prove rule behavior only. Metrics/tolerances remain OPEN until an approved representative corpus and measurement method exist.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state transitions), Pydantic (typed event records), pytest (boundary/regression tests), and OpenTelemetry Python (event lineage). This is a domain-specific quality rubric, not a global ranking claim.
