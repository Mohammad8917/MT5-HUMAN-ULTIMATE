# Support/resistance role reversal rules

**Specification ID:** MS-LEVEL-008  
**Domain owner:** 10-market-structure (Descriptive Rulebook)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory CAPs pass with independent evidence.

## 1. Single responsibility

Define evidence-based candidate role reversal after a previously established level is breached and subsequently tested.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, external/broker data, hidden candle history, tick/depth/order-book access, drawing-object lifecycle, UI execution, authorization, trade entry/exit, position sizing or buy/sell recommendation. No MT5 Python API or MQL5 bridge.

## 3. Owner and consumers

Owner: 10-market-structure. Allowed consumers: 09-market-data, 08-chart, 11-intelligence, 13-drawing, 18-validation. Public immutable contracts only; no private imports and no dependency cycles. Outputs are descriptive candidate records, not commands.

## 4. Allowed and forbidden dependencies

Allowed: fresh visible observations and provenance from 09-market-data, chart identity/geometry/time-price anchors from 08-chart, shared contracts from 03-contracts and immutable versioned rule configuration. Forbidden: direct UI/OS calls, MT5/broker/network APIs, other-domain internals, unverified indicators, mutable global rule state and undocumented heuristics.

## 5. Inputs and outputs

Inputs: identified chart/symbol/timeframe, fresh visible candles and axis observations, source frame hashes, confirmed reference levels, price precision, prior event state and rulebook version. Outputs: immutable descriptive candidate with explicit boundaries/anchors, rule version, source evidence, confirmation state, uncertainty, invalidation and expiry. Missing prerequisites produce UNKNOWN/ABSTAIN.

## 6. Operational contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-003; CT-INTEL-002; CT-DATA-001. Normative definitions are governed by Advanced Market Structure and Multi-Timeframe Acceptance PH-01 and the PH-01 Capability Acceptance Matrix. Role reversal is not inferred from a single crossing; the qualifying retest and reaction conditions must be visible.

Every candidate must be reproducible from visible source observations and a versioned rule. Distinguish candidate, confirmed, invalidated, mitigated/filled, expired and ambiguous states where applicable. No look-ahead or extrapolation beyond the viewport. Price tolerances must be explicit, evidence-backed and precision-aware. Candidate zones/references are not proof of actual market orders or institutional intent.

## 7. Errors and uncertainty

Represent stale/mismatched frame, unreadable candle/axis, insufficient sequence, ambiguous anchor, precision below required threshold, correlated evidence, rule-version mismatch, overlap/duplicate, invalidation and cancellation. Preserve alternatives and abstain rather than force a pattern/level.

## 8. Security and privacy

Visual content is untrusted. Minimize retention and redact unrelated account/personal information. No output authorizes drawing, UI or trading actions.

## 9. State, concurrency and lifecycle

Rules are immutable and versioned per run. Candidates are immutable and chart/timeframe/evidence-generation scoped. Concurrent runs cannot mix evidence or rule versions. Corrections supersede records with lineage. Bounded caches and deterministic cancellation are mandatory.

## 10. Traceability

Engineering Constitution 2026 §§32 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002 and, where evidence synthesis applies, CAP-INTEL-004; gates G-FRESHNESS, G-PROVENANCE and G-TRACE. Related contracts: CT-INTEL-002, CT-INTEL-004 and CT-DATA-001. Exact 41-section links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for rule boundaries, precision and candidate-state transitions; contract tests for output schemas; integration tests using actual MT5 visual evidence; positive/negative/boundary fixtures; near-miss and ambiguous examples; stale evidence, chart/timeframe mismatch, missing candles, invalidation/expiry, overlap and duplicate cases; deterministic replay; independent labeled-corpus review. Negative tests must prove abstention. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe, frame hashes, visible candle/anchor IDs, rulebook version, corpus/labeler version, exact commands/output, expected/actual classification, false-positive/false-negative and abstention analysis, and independent Validation review. Synthetic tests prove only rule logic. Thresholds remain OPEN until approved corpus and protocol exist.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit semantics), Pydantic (typed candidate models), pytest (adversarial/property tests), and OpenTelemetry Python (lineage). This is a domain-specific quality rubric, not a global ranking claim.
