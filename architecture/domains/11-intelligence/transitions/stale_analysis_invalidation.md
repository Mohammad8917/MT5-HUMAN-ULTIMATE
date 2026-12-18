# Stale analysis invalidation

**Specification ID:** INT-TRANS-003  
**Domain owner:** 11-intelligence (Cross-Timeframe Synthesis and Abstention)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## 1. Single responsibility

Define invalidation of analyses whose source observations, chart identity or required timeframe evidence are no longer fresh/valid.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, raw market-data extraction, market-structure rulebook ownership, native-tool catalog, drawing-object lifecycle, UI execution, authorization, trade recommendation or order execution. No MT5 Python API, MQL5 bridge, broker/external feed or hidden market data.

## 3. Owner and consumers

Owner: 11-intelligence. Allowed consumers: 06-observation, 08-chart, 09-market-data, 10-market-structure, 14-safety, 18-validation. Public immutable versioned contracts only. No private cross-domain imports or dependency cycles. This domain owns analysis lifecycle semantics, not source observation or UI actions.

## 4. Allowed and forbidden dependencies

Allowed: evidence/provenance from 09-market-data, chart identity/viewport from 08-chart, versioned descriptive events from 10-market-structure, shared contracts from 03-contracts and independent verdicts from 18-validation. Forbidden: direct UI/OS calls, MT5/broker/network APIs, direct database access, private imports and mutable global analysis state.

## 5. Inputs and outputs

Inputs: analysis-cycle ID, symbol/chart identity, configured timeframe roles, per-timeframe observations/events, source evidence IDs/hashes, freshness and geometry generations, rule/model versions and previous analysis reference. Outputs: immutable transition/reassessment/supersession/invalidation decision, reasons, affected claims, required refresh scope and provenance. Missing or contradictory prerequisites produce UNKNOWN/BLOCKED.

## 6. Contract and invariants

Capabilities: CAP-INTEL-002; CAP-INTEL-003; CAP-OPS-001; CT-INTEL-002/003. Normative requirements: Advanced Market Structure and Multi-Timeframe Acceptance PH-01 MTF, freshness, evidence and abstention requirements; PH-01 Capability Acceptance Matrix. Define invalidation of analyses whose source observations, chart identity or required timeframe evidence are no longer fresh/valid.

A state transition must be explicit and deterministic. Distinguish current, stale, invalidated, superseded and unknown. Never reuse source evidence after its validity conditions fail. A new analysis cycle must not silently overwrite previous records. No forced MTF agreement and no numerical confluence score without independent calibration approval.

## 7. Errors and uncertainty

Represent partial refresh, missing timeframe, symbol/chart mismatch, geometry generation mismatch, stale frame, rule-version incompatibility, conflicting outputs, failed cancellation and incomplete supersession lineage. Preserve the last known state only as historical, never as current proof.

## 8. Security and privacy

Use approved evidence only; minimize retained screenshots and redact account/personal information. No lifecycle transition authorizes interaction or trading. No buy/sell or account management recommendations.

## 9. State, concurrency and lifecycle

Analysis records are immutable. Updates create a new cycle with explicit predecessor/superseded-by links. Concurrent timeframe tasks must be joined only when their symbol, chart, capture and rule versions are compatible. Cancellation and shutdown must leave a deterministic incomplete/blocked state, not partial success.

## 10. Traceability

Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003, CAP-DATA-001 and CAP-OPS-001; related CT-INTEL-002/003 and gates G-FRESHNESS, G-PROVENANCE, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for lifecycle transition graph and idempotent supersession; contract tests for analysis-cycle lineage; integration tests with real supported MT5 captures; fault injection for timeframe refresh failure, stale/mismatched chart, resize/zoom/scroll, symbol/timeframe change, rule-version change, cancellation and partial completion; tests proving stale analyses cannot drive downstream proposals; deterministic replay; independent validation. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, cycle IDs, source frame hashes, chart identity and timeframe roles, freshness/generation values, rule versions, exact commands/output, expected/actual transition and independent reviewer. Mocks prove lifecycle logic only; target claims require real visual evidence. Thresholds remain OPEN pending approved workload/corpus.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state transitions), Pydantic (typed lifecycle records), pytest (fault/regression tests), SQLAlchemy (immutable/versioned record discipline where relevant) and OpenTelemetry Python (trace lineage). This is a domain-specific quality rubric, not a global ranking claim.
