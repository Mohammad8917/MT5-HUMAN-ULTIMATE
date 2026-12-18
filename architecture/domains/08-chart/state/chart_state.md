# Canonical chart state

**Specification ID:** CHART-STATE-001  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Define the immutable aggregate state and consistency rules for chart identity, metadata, geometry, viewport and generation.

## 2. Non-responsibilities

No market analysis or trading advice; no drawing-object ownership/lifecycle; no native-tool inventory; no raw mouse/keyboard execution; no human authorization; no persistence implementation; no orchestration. No MT5 Python API, MQL5 bridge, external market data or hidden chart history.

## 3. Owner and allowed consumers

Owner: 08-chart. Allowed consumers: 06-observation, 07-terminal, 11-intelligence, 13-drawing, 14-safety. Consumers interact only through versioned public contracts. Private cross-domain imports and dependency cycles are forbidden.

## 4. Dependency policy

Allowed: chart identity, observation/evidence references, immutable chart geometry/viewport primitives and explicitly injected ports. Forbidden: direct OS or MT5 API access, external network data, mutable module globals, undocumented defaults, unbounded caches and imports from other domains' internals.

## 5. Inputs and outputs

Inputs: identified chart, fresh evidence frame, observed metadata, geometry/viewport/axis records, generation identifiers and explicit expected state where relevant. Outputs: immutable typed state or verification result, provenance references, confidence/uncertainty and explicit invalidation/error status. Contradictions or missing evidence produce UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-CHART-001; CAP-CHART-002; CT-CHART-001; CT-CHART-002. Related contracts: CT-CHART-001 and CT-CHART-002; CT-INT-003 applies only to the interaction-owned verification workflow. A state snapshot must be internally consistent, evidence-linked and bound to one chart identity and generation.

State must not combine observations from different chart identities, frame times or geometry generations unless a contract explicitly defines and validates the reconciliation. Unknown fields remain unknown; no fabricated values or silent fallback. All state-changing UI interactions remain subject to human confirmation and the allowlisted visual-only policy.

## 7. Errors and uncertainty

Represent identity mismatch, stale evidence, inconsistent snapshot, generation mismatch, unsupported layout, ambiguous recognition, partial update, timeout, cancellation and postcondition failure. Preserve evidence and distinguish FAIL, BLOCKED, OPEN and NOT PROVEN; do not convert absence of evidence into PASS.

## 8. Security and privacy

Treat image/OCR and UI metadata as untrusted. Minimize captured/retained data, redact account/personal information and enforce approved access/retention. No chart state authorizes order or account actions.

## 9. State, concurrency and lifecycle

State snapshots are immutable and generation-bound. Updates are serialized per chart or concurrency invariants are proven. Resource ownership and cancellation/shutdown are explicit. No hidden shared mutable state; caches are bounded and invalidated on identity, geometry, layout or viewport changes.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-CHART-001/002 and relevant gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-VERIFY and G-LIFECYCLE; Advanced Market Structure PH-01 where chart-state evidence is consumed. Section 41 mapping must be maintained centrally; this file does not claim that every one of the 41 sections applies.

## 11. Required tests

Unit tests for immutable state invariants and transition logic; contract tests for CT-CHART-001/002; integration tests on supported real MT5 builds; concurrency/race tests for per-chart updates; fault injection for stale/mixed evidence, target switch, resize/DPI/layout/axis changes, partial update, timeout and cancellation; negative tests proving UNKNOWN and failed postconditions stop dependent work. No silent skips or weakened assertions.

## 12. Acceptance evidence

Evidence must identify commit/build/configuration, OS/MT5/display version, chart identity, screenshot/frame hashes, source provenance, test command/output, expected and actual state, and independent verifier. Mocks prove only isolated logic, not target-runtime state recognition. Thresholds remain OPEN until workload and measurement protocol are approved.

## 13. Benchmark rubric

Review against CPython (state semantics), Pydantic (validated immutable boundaries), pytest (contract/regression tests), SQLAlchemy (transaction/state discipline where relevant) and OpenTelemetry Python (traceability). These are relevant engineering references, not a ranking or equivalence claim.
