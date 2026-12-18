# Trend channel candidate validation

**Specification ID:** MS-TREND-001  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define evidence and geometric constraints for descriptive trend-channel candidates anchored to validated swings.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 08-chart, 11-intelligence, 13-drawing, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs are descriptive candidate/state records, not action commands.

## 4. Allowed and forbidden dependencies

Allowed: visible candle/price/time observations and provenance from 09-market-data, chart identity/geometry/anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rules. Forbidden: direct UI/OS calls, MT5/broker/network APIs, unverified indicators, other-domain internals, mutable global rule state and undocumented assumptions.

## 5. Inputs and outputs

Inputs: identified chart/symbol/timeframe, fresh visible candle sequence, source frame hashes, price/time anchors, precision and viewport metadata, prior confirmed structure and rulebook version. Outputs: immutable candidate/classification with anchor references, required/observed confirmation window, timeframe, rule version, provenance, uncertainty, invalidation and expiry. Missing required candles or stale evidence yields UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-003; CT-INTEL-002; CT-CHART-002. Normative definitions are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. A channel is a candidate geometric interpretation; insufficient anchors or invalid transforms require abstention.

Every candidate and confirmed state must be reproducible from visible source observations and a versioned rule. A swing requiring future candles remains PROVISIONAL until those candles are actually visible. No look-ahead, off-screen assumption or extrapolation. Distinguish structural direction from prediction; no probability claim without calibration.

## 7. Errors and uncertainty

Represent insufficient candle window, stale frame, ambiguous extrema, precision ambiguity, contradictory swing sequence, invalid anchor, geometry-generation mismatch, rule-version mismatch and cancellation. Preserve alternative interpretations and abstain rather than force a trend/channel.

## 8. Security and privacy

Visual evidence is untrusted. Minimize retention and redact unrelated account/personal UI data. No classification authorizes a UI action or trading recommendation.

## 9. State, concurrency and lifecycle

Rules and published structure states are immutable/versioned. Results are scoped to one chart identity, timeframe and evidence generation. Concurrent analyses cannot mix source frames or rule versions. Supersede records with lineage; bounded caches and deterministic cancellation are mandatory.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003 and, for overlay consumers, CAP-TOOLS-003; gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Related contracts: CT-INTEL-002, CT-INTEL-003, CT-DATA-001 and CT-CHART-002 as applicable. Exact 41-section links must be maintained centrally.

## 11. Required tests

Unit/property tests for extrema, candle-window and state-transition boundaries; contract tests for output schemas; integration tests with real supported MT5 visual evidence; positive/negative/boundary fixtures; no-look-ahead; partial viewport and missing future confirmation bars; gaps, equal highs/lows, volatility/scale changes, timeframe mismatch, stale frames and invalidation; deterministic replay; independent labeled-corpus review. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source frame hashes and visible candle IDs, rulebook version, corpus/labeler version, exact commands/output, expected/actual state, error analysis and independent Validation review. Synthetic tests prove only rule logic. Thresholds remain OPEN pending approved corpus and methodology.

## 13. Benchmark rubric

Review relevant practices from CPython (state semantics), Pydantic (typed state models), pytest (property/regression tests), Pillow (visible evidence handling) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
