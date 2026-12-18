# Trendline candidate validation

**Specification ID:** MS-TREND-005  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define candidate trendline anchor selection, tolerance, validation and invalidation from confirmed visible swings.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 08-chart, 11-intelligence, 13-drawing, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs are descriptive candidate zones, never execution instructions.

## 4. Allowed and forbidden dependencies

Allowed: visible candle/price/time observations and provenance from 09-market-data, chart identity/geometry/time-price anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rule configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, unverified indicators, other-domain internals, mutable global rule state and undocumented heuristic defaults.

## 5. Inputs and outputs

Inputs: identified chart/symbol/timeframe, fresh visible candle sequence, source frame hashes, price/time anchors, precision/freshness metadata, prior structure state and rulebook version. Outputs: immutable zone candidate with exact boundaries, timeframe, source candles, qualification rule, status (PROVISIONAL/CONFIRMED/INVALIDATED/MITIGATED/EXPIRED/AMBIGUOUS), confidence/uncertainty, overlap/duplicate relationships and provenance. Missing inputs yield UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-003; CT-INTEL-002; CT-CHART-002. Normative definitions are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. Trendline geometry must use valid time/price anchors and current transform; visually convenient unconfirmed anchors are prohibited.

Every zone must identify origin candle/group, required structural/displacement condition, proximal/distal boundaries, timeframe, creation evidence, freshness, touch/mitigation/fill state and invalidation/expiry rule. Boundary inclusivity, minimum resolvable size and overlap/duplicate semantics must be explicit and versioned. No look-ahead or extrapolation beyond visible data. Never claim an OB proves institutional positions or a liquidity zone exposes resting orders.

## 7. Errors and uncertainty

Represent missing candles, unreadable boundaries, insufficient price precision, stale evidence, ambiguous origin, weak/absent displacement, contradictory structure, overlapping candidates, generation mismatch and rule-version mismatch. Preserve competing zones and abstain if qualification is not complete.

## 8. Security and privacy

Visual evidence is untrusted. Minimize retention and redact account/personal UI data. A zone proposal does not authorize drawing or any trading action.

## 9. State, concurrency and lifecycle

Rulebook and zone records are immutable/versioned. Zone state transitions are explicit and evidence-triggered. Results are scoped to chart identity, timeframe and evidence generation. Concurrent runs cannot mix evidence/rules. Supersede records with lineage; bounded caches and deterministic cancellation are mandatory.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01 §§3.4/3.5 and related evidence/rulebook/corpus requirements; PH-01 Capability Acceptance Matrix CAP-INTEL-002 and CAP-TOOLS-003 where overlays are proposed; gates G-FRESHNESS, G-PROVENANCE, G-OWNERSHIP and G-TRACE. Related contracts: CT-INTEL-002, CT-DATA-001 and CT-CHART-002. Exact 41-section links must be maintained centrally.

## 11. Required tests

Positive/negative/boundary tests for exact candle-sequence and qualification rules; near-miss and false-candidate fixtures; wick/close semantics where relevant; price precision/minimum-gap limits; partial/full fill or mitigation; overlap/duplicate handling; stale frames, timeframe mismatch, invalidation/expiry and no-look-ahead; deterministic replay; independent labeled corpus review. Contract and integration tests must include real supported MT5 visual evidence. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source frame hashes and candle IDs, exact rulebook version, corpus/labeler version, exact commands/output, expected/actual zone boundaries/state, false-positive/false-negative and abstention analysis, and independent Validation review. Synthetic tests prove only rule logic. Thresholds remain OPEN pending approved corpus and methodology.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed zone models), pytest (adversarial/property tests), Pillow (visible evidence boundaries) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
