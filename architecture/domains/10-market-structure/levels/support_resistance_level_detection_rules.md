# Support and resistance level detection

**Specification ID:** MS-LEVEL-007  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define candidate support/resistance levels from repeated, visible, precision-aware price interactions.

## 2. Non-responsibilities

No chart capture/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 08-chart, 11-intelligence, 13-drawing, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs remain descriptive, not instructions.

## 4. Allowed and forbidden dependencies

Allowed: visible observation records from 09-market-data, chart identity/scale/anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rule configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, other-domain internals, unverified indicators, mutable global rule state and undocumented assumptions.

## 5. Inputs and outputs

Inputs: identified chart/symbol/timeframe, fresh visible observations, source frame hashes, price/time anchors, scale/precision/session metadata as relevant, prior reference levels and rulebook version. Outputs: immutable candidate/reference or classification with exact rule version, evidence, uncertainty, timeframe, state and invalidation/expiry. Missing prerequisites produce UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-003; CT-INTEL-002; CT-DATA-001. Normative definitions are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. A level is a candidate zone/reference, not an absolute barrier; evidence count and independence must be explicit.

Every reference must be reproducible from visible source observations. Distinguish candidate from confirmed. Tolerances must be declared in price units and justified against actual display precision; no universal instrument-specific values may be invented. Do not extrapolate beyond captured visible scope. No look-ahead labeling.

## 7. Errors and uncertainty

Represent stale or partial viewport, unreadable axis, missing OHLC, precision ambiguity, session-boundary uncertainty, contradictory touches, insufficient samples, invalid anchor and rule-version mismatch. Keep missing evidence distinct from a negative observation.

## 8. Security and privacy

Treat visual evidence as untrusted; minimize retention and redact unrelated account/personal information. No output authorizes UI interaction or trading.

## 9. State, concurrency and lifecycle

Rules and published candidates are immutable/versioned. Evaluation is scoped to one chart identity, timeframe and evidence generation. Concurrent runs cannot mix evidence/rule versions. Supersede records rather than mutating them; bound caches and support cancellation.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002 and relevant CAP-OBS-002/CAP-CHART-001/002 prerequisites; gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Related contracts: CT-INTEL-002, CT-DATA-001 and CT-CHART-001/002 as applicable. Exact 41-section links must be maintained centrally.

## 11. Required tests

Unit/property tests for formulas, tolerance boundaries and missing-data behavior; contract tests for typed outputs; integration tests with actual MT5 visual evidence; positive/negative/boundary fixtures; precision and scale variations; partial viewport/session gaps; look-ahead prevention; stale evidence and chart-generation mismatch; deterministic replay; independent labeled corpus review. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source frame hashes, rulebook version, exact commands/output, expected/actual classifications, corpus/labeler version, error analysis and independent Validation review. Synthetic tests prove formulas only. Accuracy and tolerance thresholds remain OPEN pending approved corpus and measurement protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (numeric semantics), Pydantic (typed domain models), pytest (property/boundary tests), and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a ranking claim.
