# Price-indicator divergence classification

**Specification ID:** MS-DIV-001  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define descriptive price-versus-indicator divergence candidates only when the indicator's visible identity, parameters and observations are verified.

## 2. Non-responsibilities

No chart capture/OCR implementation, chart geometry ownership, external/broker market data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing, stop-loss/profit-target or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 12-analysis-tools, 11-intelligence, 18-validation. Inputs arrive through public immutable contracts only; no private imports or dependency cycles. This domain publishes descriptive events/candidates, not execution commands.

## 4. Allowed and forbidden dependencies

Allowed: visible observation records and provenance from 09-market-data, chart identity/geometry/time-price anchors from 08-chart, shared contracts from 03-contracts, and explicitly versioned rule configuration. Forbidden: direct UI/OS calls, direct MT5/broker/network APIs, unverified indicator state, other-domain internals, mutable global rule state and undocumented third-party definitions.

## 5. Inputs and outputs

Inputs: fresh visible observations, confirmed/provisional swing references, chart identity, symbol/timeframe, time/price anchors, precision metadata, rulebook version and source evidence IDs. Outputs: immutable descriptive event/candidate with prior state, rule version, reference level, timeframe, event time/price, wick/close semantics, confirmation status, confidence/uncertainty, invalidation and provenance. Missing or conflicting prerequisites yield UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-001; CAP-TOOLS-002; CT-INTEL-002; CT-TOOLS-001. Normative analytical semantics are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01, especially its applicable market-structure sections and corpus/test requirements. No indicator is assumed present or valid; divergence is descriptive evidence, never a trade recommendation.

Every event/candidate must be reproducible from its visible source observations and exact rule version. Distinguish PROVISIONAL, CONFIRMED, INVALIDATED, EXPIRED, AMBIGUOUS and UNKNOWN. No look-ahead: a pivot requiring future candles cannot be confirmed until those candles are visibly available. Wick crossing and close-confirmed break are never conflated. Zones/events are candidate interpretations, not proof of institutional intent, resting orders or broker liquidity.

## 7. Errors and uncertainty

Represent stale/mismatched evidence, insufficient visible candles, unresolved swing, precision below required tolerance, ambiguous break, contradictory prior state, unsupported indicator, rule-version mismatch, out-of-domain chart and invalidated anchor. Preserve alternative outcomes and abstain rather than force a label.

## 8. Security and privacy

Treat OCR/visual observations as untrusted. Do not retain unrelated account/personal UI data. Market labels cannot authorize actions. No order/account-changing action or trade recommendation is permitted.

## 9. State, concurrency and lifecycle

Rule definitions are immutable and versioned per analysis cycle. Outputs are immutable snapshots. Deterministic evaluation is required for identical evidence/rule versions within the declared deterministic domain. Concurrent analyses must not mix rule versions or chart generations. Supersede rather than mutate published results.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002 and, where applicable, CAP-INTEL-004, CAP-TOOLS-001/002 and gates G-FRESHNESS, G-PROVENANCE, G-TRACE. Related contracts include CT-INTEL-002 and CT-DATA-001. Exact 41-section links must be registered centrally; this file does not claim blanket coverage.

## 11. Required tests

Positive, negative and boundary cases for the exact rule; wick-only versus close-confirmed; no-look-ahead; ambiguous/insufficient evidence; invalidation/expiry; stale frames; timeframe/symbol mismatch; precision limits; conflicting structures; deterministic replay; rule-version migration. Use independently labeled corpus fixtures and report false positives, false negatives and abstention separately. Contract and integration tests must include real supported MT5 visual evidence. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source frame hashes, visible candle/anchor IDs, rulebook version, labeled corpus/version, exact test commands/output, expected/actual classifications, error analysis and independent Validation review. Synthetic fixtures prove only rule logic; they cannot prove target visual extraction. Metrics and thresholds remain OPEN until corpus, sample size and measurement protocol are approved.

## 13. Benchmark rubric

Review relevant practices from CPython (deterministic semantics), Pydantic (typed event contracts), pytest (regression/property tests), pandas only if tabular analysis is explicitly approved, and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a ranking claim.
