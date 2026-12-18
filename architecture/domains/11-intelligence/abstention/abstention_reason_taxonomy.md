# Abstention reason taxonomy

**Specification ID:** INT-ABST-001  
**Domain owner:** 11-intelligence (Cross-Timeframe Synthesis and Abstention)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## 1. Single responsibility

Define typed, stable reasons for refusing to produce an analysis conclusion when evidence or prerequisites are insufficient.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, raw market-data extraction, market-structure rulebook ownership, native-tool catalog ownership, drawing-object lifecycle, UI execution, authorization, trade recommendation or order execution. No MT5 Python API, MQL5 bridge, broker/external feed, hidden candles, tick history or order-book data.

## 3. Owner and consumers

Owner: 11-intelligence. Allowed consumers: 09-market-data, 10-market-structure, 12-analysis-tools, 13-drawing, 18-validation. Consume/publish only approved immutable versioned contracts. No private cross-domain imports or dependency cycles. This domain synthesizes accepted descriptive evidence; it does not reimplement upstream ownership.

## 4. Allowed and forbidden dependencies

Allowed: versioned descriptive events/candidates from 10-market-structure, visible observation and provenance from 09-market-data, chart identity/viewport contracts from 08-chart, verified tool metadata from 12-analysis-tools where needed, shared contracts from 03-contracts and explicit configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, direct database access, mutable global analysis state, private domain imports and unverified external indicators.

## 5. Inputs and outputs

Inputs: immutable analysis-cycle context, per-timeframe evidence and rule outputs, freshness/identity verdicts, provenance, independent/correlated evidence relationships, approved rule versions and uncertainty. Outputs: descriptive synthesis, competing interpretations, conflict map, confidence components, abstention/no-conclusion status and complete lineage. Missing prerequisites produce BLOCKED/UNKNOWN/ABSTAIN, not a guessed conclusion.

## 6. Contract and invariants

Capabilities: CAP-INTEL-002; CAP-INTEL-003; CAP-INTEL-004; CT-INTEL-001..004. Normative requirements: Advanced Market Structure and Multi-Timeframe Acceptance PH-01, especially its MTF, confluence, confidence, abstention and evidence sections; PH-01 Capability Acceptance Matrix. Every abstention must identify the failed prerequisite and stop dependent analysis/drawing; unknown is not a weak pass.

Separate raw observation, derived event, interpretation and tool proposal. Do not double-count correlated indicators/evidence. No naïve majority vote or arbitrary additive confluence score. A numerical score is prohibited until definition, calibration, representative corpus, error cost and threshold are independently approved. A score is not a probability without calibration evidence. Never convert descriptive analysis into buy/sell or other trading advice.

## 7. Errors and uncertainty

Represent stale/missing timeframe, chart/symbol mismatch, conflicting structures, correlated evidence, uncalibrated confidence, unsupported tool, out-of-domain input, invalidated anchor, rule-version mismatch and cancellation. Preserve source-specific causes and alternatives; no silent fallback.

## 8. Security and privacy

Treat all visual observations and OCR as untrusted. Minimize retained evidence and redact account/personal information. No text or analysis can authorize an action. Order/account actions and trading recommendations are prohibited.

## 9. State, concurrency and lifecycle

Analysis-cycle inputs and outputs are immutable snapshots. A cycle is bound to symbol, chart identity, timeframe set, evidence generation and exact rule/model versions. Concurrent tasks must not mix incompatible snapshots. Supersede outputs when evidence changes; cancellation and resource lifecycle are explicit and deterministic.

## 10. Traceability

Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003/004, related CT-INTEL-002/003/004 and gates G-FRESHNESS, G-PROVENANCE, G-TRACE and G-LIFECYCLE. Exact Section 41 subrequirement mapping must be maintained centrally; this file does not claim all 41 requirements are directly applicable.

## 11. Required tests

Unit/property tests for taxonomy, state transitions and aggregation invariants; contract tests for CT-INTEL schemas; integration tests with real supported MT5 visual evidence; fixtures for aligned/conflicting/missing/stale timeframes, correlated indicators, alternative hypotheses, OOD conditions, unsupported tools and no-conclusion cases; fault injection for cancellation/partial completion; deterministic replay; independent validation. Negative tests must prove downstream drawing is blocked on abstention. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe set, source frame hashes, upstream contract/rule versions, corpus and labeler provenance, exact commands/output, expected/actual synthesis, false-positive/false-negative and abstention analysis, and independent verifier. Mocks prove only bounded logic. Calibration/quality thresholds remain OPEN pending approved corpus and methodology.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed synthesis models), pytest (adversarial/contract tests), and OpenTelemetry Python (lineage). This is a domain-specific quality rubric, not a global ranking claim.
