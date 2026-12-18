# Postconditions for viewport adjustments

**Specification ID:** CHART-ADJ-001  
**Domain owner:** 08-chart (Chart Engine)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until every applicable mandatory gate passes.

## 1. Single responsibility

Define observable success criteria for zoom, pan, recenter and fit operations without assuming the UI accepted an input.

## 2. Explicit non-responsibilities

This file does not own market interpretation, trading decisions, drawing-object ownership/lifecycle, native-tool inventory, OS input execution, human-approval policy, persistence implementation, or application orchestration. It defines no broker/external market-data access and no MT5 Python API or MQL5 bridge.

## 3. Ownership and consumers

Owner: 08-chart. Allowed consumers: 05-interaction, 06-observation, 14-safety. Consumers use published contracts only; they may not import this domain's private implementation. No reverse dependency is permitted.

## 4. Allowed and forbidden dependencies

Allowed: domain-owned immutable contracts, approved time/price primitives, observation evidence references, and explicitly injected ports. Forbidden: imports from other domains' internals; direct OS/mouse/keyboard calls; direct MT5 APIs; market-structure/intelligence/drawing internals; global mutable state; network or external market data; cyclic dependencies.

## 5. Inputs and outputs

Inputs: identified chart snapshot, fresh visual evidence reference, chart identity, viewport/axis observations, monotonic generation identifiers, and explicit adjustment intent where applicable. Outputs: typed policy decision, validated state transition/postcondition result, uncertainty reasons, and provenance references. Missing, stale, contradictory or unbound inputs produce UNKNOWN/ABSTAIN, never guessed defaults.

## 6. Contract and invariants

Primary capabilities: CAP-CHART-001 and CAP-CHART-002. Related contracts: CT-CHART-001, CT-CHART-002 and, where UI state is involved, CT-WIN-003. A fresh post-action observation must show the requested viewport property; otherwise outcome is UNKNOWN and dependent actions stop.

All coordinates are scoped to a chart identity and geometry generation. Pixel coordinates are ephemeral; durable anchors use visible time/price semantics only when those values are actually observed and validated. No future/unseen candle, tick history, depth, order book or volume-at-price may be inferred.

## 7. Errors and uncertainty

Represent at least: target mismatch, stale evidence, unsupported mode, ambiguous recognition, invalid geometry, generation mismatch, timeout, partial transition, failed postcondition and cancellation. Preserve the original cause and evidence reference. Do not silently coerce invalid values or report success after an input event alone.

## 8. Security and privacy

Treat screenshots/OCR as untrusted input. Minimize captured regions and retained data; redact account/personal information under the approved privacy policy. Never interpret chart text as authorization or executable instruction. No order/account-changing action is permitted.

## 9. State, concurrency and lifecycle

State ownership is explicit and scoped to one chart identity. Updates are serialized per chart or protected by a documented concurrency primitive. Generation changes invalidate dependent mappings. Cancellation and shutdown release resources deterministically; no hidden singleton or shared mutable chart state.

## 10. Traceability

Normative sources: Engineering Constitution 2026 (especially §§17.2, 24.2 and 31); PH-01 Capability Acceptance Matrix (CAP-CHART-001/002 and G-IDENTITY, G-FRESHNESS, G-VERIFY, G-LIFECYCLE); Advanced Market Structure and Multi-Timeframe PH-01 where visible chart evidence is a prerequisite. Constitution Section 41 applicability must be mapped by the central traceability register; this file does not claim all 41 sections apply directly.

## 11. Required tests

Unit: boundary and state-transition tests. Property-based: geometry/generation invariants where applicable. Contract: CT-CHART-001/002 conformance. Integration: real observation adapter and supported MT5 target. Fault injection: stale frame, target switch, resize/DPI/zoom/scroll, timeout, cancellation, partial completion and failed postcondition. Safety: prove prohibited actions are unreachable. Tests must not be skipped or weakened.

## 12. Acceptance evidence

Record exact commit/build/configuration, target Windows and MT5 versions, chart identity, fixture/frame hashes, test commands, expected/actual results, logs and independent verifier. Mocks prove only consumer logic; they do not prove MT5 or display behavior. Thresholds remain OPEN until approved workload and measurement protocol exist.

## 13. Review and benchmark rubric

Review against relevant practices from CPython (explicit semantics), Pydantic (boundary validation), pytest (deterministic behavioral tests), Pillow (image/coordinate handling), and OpenTelemetry Python (provenance/diagnostics). These are engineering references, not a ranking or claim of equivalence.
