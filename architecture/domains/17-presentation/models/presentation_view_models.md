# Presentation View Models

- **Specification ID:** PRES-VM-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define immutable, display-ready view-model shapes that project application query results into UI-safe fields. View models are not domain entities or persistence records.

## Ownership and schema
Presentation owns display labels, grouping, formatting hints and UI-only affordances. Application/domain own semantic status and identifiers. Each view model declares schema/version, stable identity, source operation/evidence references where appropriate, freshness timestamp, uncertainty/status, and fields required by its view.

## Data rules
Never discard distinctions among SUCCESS, FAILED, UNKNOWN, ABSTAIN, STALE, BLOCKED, OPEN, NOT PROVEN and DEFERRED. Do not convert missing numeric values to zero, missing confidence to 100%, or UNKNOWN to healthy. Preserve units and confidence scale. Format copies for display; do not mutate source snapshots. Sensitive fields are excluded by default and included only through approved projection.

## Updates and compatibility
Projection is deterministic for the same query result, locale and display timezone. Schema changes are versioned and backward compatibility is explicit. Large images/artifacts are referenced by controlled IDs/URLs, not embedded in view-model payloads.

## Tests
Schema validation, immutability, deterministic projection, stale-state handling, localization, redaction, missing/unknown fields, and compatibility tests.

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