# Dealing range selection rules

**Specification ID:** MS-RANGE-001  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define evidence-backed selection and invalidation of dealing-range endpoints for descriptive premium/discount context.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 08-chart, 11-intelligence, 13-drawing, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs are descriptive states/candidates, never execution instructions.

## 4. Allowed and forbidden dependencies

Allowed: fresh visible observations from 09-market-data, chart identity/geometry/time-price anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rule configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, unverified indicators, other-domain internals, mutable global rule state and undocumented heuristic defaults.

## 5. Inputs and outputs

Inputs: identified chart/symbol/timeframe, fresh visible observations and source hashes, confirmed structural anchors, precision/freshness metadata, prior state and rulebook version. Outputs: immutable descriptive state/candidate with exact anchors, timeframe, rule version, provenance, confidence/uncertainty, confirmation status, invalidation and expiry. Missing or contradictory prerequisites yield UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-003; CT-INTEL-002; CT-DATA-001. Normative definitions are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. Endpoints must be explicit, confirmed and timeframe-bound; no arbitrary range selection to force a desired label.

All endpoints, thresholds, candle sequences and formula inputs must be explicit and versioned. Distinguish observed values from calculated values and estimates. A calculation is valid only when all required source fields and precision are available. No look-ahead, hidden history or unsupported interpolation. Any candidate must carry source evidence and remain provisional until its confirmation rule passes.

## 7. Errors and uncertainty

Represent insufficient viewport, missing candle fields, stale evidence, unresolved swing, ambiguous endpoint, precision failure, conflicting structures, rule-version mismatch, invalidated range and cancellation. Preserve uncertainty; do not silently select alternate anchors.

## 8. Security and privacy

Visual evidence is untrusted. Minimize retention and redact account/personal information. No analytical state grants action authority or trading permission.

## 9. State, concurrency and lifecycle

Rule versions and published states are immutable. Every output is scoped to chart identity, timeframe and evidence generation. Concurrent runs cannot mix evidence or rule versions. Supersede records with lineage; bounded caches and deterministic cancellation are mandatory.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003 and relevant CAP-VAL-001; gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Related contracts: CT-INTEL-002, CT-INTEL-003 and CT-DATA-001. Exact 41-section links must be maintained centrally.

## 11. Required tests

Unit/property tests for formulas, classification boundaries and state transitions; contract tests for output schemas; integration tests with real supported MT5 visual evidence; positive/negative/boundary fixtures; missing/partial viewport; precision and timeframe changes; invalidation; look-ahead prevention; rule-version compatibility; deterministic replay; independent labeled-corpus review. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, source frame hashes, rulebook version, exact commands/output, expected/actual result, corpus/labeler version, error analysis and independent Validation review. Synthetic tests prove only calculations/rule behavior. Metrics/tolerances remain OPEN until approved corpus and methodology exist.

## 13. Benchmark rubric

Review relevant practices from CPython (numeric/state semantics), Pydantic (typed rule outputs), pytest (property and regression tests), and OpenTelemetry Python (lineage). This is a domain-specific quality rubric, not a global ranking claim.
