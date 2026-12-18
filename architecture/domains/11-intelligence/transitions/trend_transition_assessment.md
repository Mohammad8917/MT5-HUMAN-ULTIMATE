# Trend Transition Assessment

**Specification ID:** INT-TRANS-004  
**Domain owner:** 11-intelligence (Cross-Timeframe Synthesis and Abstention)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## 1. Single responsibility

Define the intelligence-level assessment of a possible transition between descriptive trend/range states, synthesizing versioned structure events and timeframe context without predicting or recommending a trade.

## 2. Non-responsibilities

Does not own swing/BOS/CHoCH rules, raw candle extraction, chart geometry, native-tool selection, drawing-object lifecycle, UI execution, authorization, persistence or trade execution. No MT5 Python API, MQL5 bridge, broker/external feed, hidden candles, tick/depth/order-book access or trading recommendations.

## 3. Owner and consumers

Owner: 11-intelligence. Allowed consumers: 09-market-data, 10-market-structure, 13-drawing and 18-validation through public contracts only. No private imports or dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: versioned descriptive structure events from 10-market-structure, fresh visible observations from 09-market-data, chart identity/viewport from 08-chart, approved MTF context and shared contracts from 03-contracts. Forbidden: direct UI/OS calls, MT5/broker/network APIs, mutable global rule state, unverified indicators and other-domain internals.

## 5. Inputs and outputs

Inputs: prior descriptive state, candidate transition events, confirmed reference swings/levels, per-timeframe evidence, freshness/provenance, conflicting/opposing evidence and exact rule versions. Outputs: immutable transition assessment with prior/new candidate states, supporting/opposing/missing evidence, per-timeframe alignment/conflict, confidence components, invalidation conditions and abstention status.

## 6. Contract and invariants

Capabilities: CAP-INTEL-002, CAP-INTEL-003 and CAP-INTEL-004. Normative requirements: Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix. A transition is descriptive and may remain provisional. A single wick, one unconfirmed swing, one timeframe or a stale capture cannot establish a confirmed transition. Preserve conflicting timeframe evidence; do not force lower timeframe detail to override higher timeframe conflict. No uncalibrated confluence score or probability claim. If mandatory evidence is missing, return UNKNOWN/ABSTAIN.

## 7. Errors and uncertainty

Represent stale/missing timeframe, conflicting structure, unconfirmed event, invalidated anchor, rule-version mismatch, correlated evidence, OOD condition, uncalibrated confidence and incomplete refresh. Preserve alternatives and exact abstention reasons.

## 8. Security and privacy

Use approved visual evidence only; minimize retention and redact account/personal information. No assessment authorizes chart interaction or trading. No buy/sell or position management advice.

## 9. State, concurrency and lifecycle

Inputs and outputs are immutable and version-bound. Each assessment is scoped to one analysis cycle, chart identity, symbol, timeframe set and evidence generation. Concurrent timeframe results may be synthesized only after compatibility validation. New evidence creates a superseding assessment with full lineage.

## 10. Traceability

Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01 MTF, transition, confluence and abstention requirements; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003/004; related CT-INTEL-002/003/004 and gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for transition state machine; contract tests for CT-INTEL-002/003/004; integration tests with real supported MT5 captures; fixtures for false transitions, unconfirmed swings, wick-only breaks, contradictory timeframes, stale/missing evidence, correlated signals, range-to-trend and trend-to-range cases; deterministic replay; no-conclusion/abstention tests; independent Validation review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe set, source frame hashes, upstream rule versions, labeled corpus/labeler provenance, exact commands/output, expected/actual transition state, false-positive/false-negative and abstention analysis, and independent verifier. Mocks prove only synthesis logic. Thresholds remain OPEN pending approved corpus and methodology.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed synthesis models), pytest (adversarial regression), and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
