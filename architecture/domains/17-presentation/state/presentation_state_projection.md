# Presentation State Projection

- **Specification ID:** PRES-STATE-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify how authoritative application events/query snapshots are reduced into presentation-owned read models and transient UI state.

## State ownership
Domain/application state remains authoritative. Presentation owns only ephemeral selection, expanded/collapsed panels, local filters, focus and unsent form drafts. It MUST NOT keep an independent mutable copy of chart truth, approval validity, drawing ownership, safety state or capability acceptance.

## Projection rules
Consume versioned events and query snapshots through published contracts. Apply monotonic sequence/version checks; detect gaps, duplicates and out-of-order events. On a gap or stale projection, mark state STALE/UNKNOWN and request a fresh snapshot through application query. Do not infer missing transitions. Terminal operation results remain visible and are not overwritten by older events.

## Concurrency and lifecycle
Projection updates are serialized per view/store or use a proven concurrency model. UI reads immutable snapshots. Dispose subscriptions on view/shell shutdown; bounded buffers and backpressure prevent unbounded memory. Reconnection/restart triggers rehydration from authoritative query, not blind replay of stale UI state.

## Privacy and safety
No secret or raw screenshot/OCR content in general state store. Approval and action status are read-only projections; only explicit user input creates a new application request. UNKNOWN is never displayed as success.

## Tests
Out-of-order/duplicate/gapped events, schema-version mismatch, stale snapshot, rehydration, concurrent updates, subscription disposal, memory bounds and immutable projections.

## Mandatory product and safety boundaries
Presentation is a rendering/input boundary only. It MUST NOT own market analysis, chart semantics, safety policy, authorization decisions, persistence, platform automation or MT5 adapters. No MT5 Python API, MQL5 bridge, external market data, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true remain mandatory. buy/sell/close/modify/new_order/one_click and aliases MUST NOT be exposed as actionable controls. Unknown/stale/denied states must be visible and cannot be converted into success.

## Dependency and state rules
Depend on application public contracts and immutable presentation projections only. No direct domain-private imports, SQL, filesystem, OS process/window APIs or vendor automation libraries. UI state is presentation-owned, ephemeral and derived from authoritative application/domain results; it cannot mutate domain state directly. User input is translated into typed application requests and revalidated downstream.

## Traceability
- **41-item requirements:** Constitution Sections 17, 24.3–24.4, 27 and 35 as applicable.
- **CAPs:** Constitution CAP-28 (interface) and relevant CAP-INT-001/002, CAP-OPS-001 and CAP-VAL-001.
- **Contracts:** application command/query/result, presentation projection, health/status and authorization contracts in 03-contracts.

## Required verification
View-model/schema tests, accessibility/localization tests, input allowlist/deny tests, stale-state handling, sensitive-data redaction, keyboard/focus behavior, and integration tests proving UI cannot bypass application/safety gates.

## Acceptance evidence
Exact commit, UI framework/runtime version, supported OS, reproducible test outputs, accessibility audit, redacted screenshots, interaction traces and independent review. A static mockup cannot prove runtime behavior.

## Benchmark rubric
Review relevant practices from Django admin, Qt/Windows accessibility guidance, WAI-ARIA principles, Pydantic and pytest. These are review references, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.