# Dashboard and Panels

- **Specification ID:** PRES-VIEW-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the presentation composition and display requirements for the dashboard and bounded panels showing terminal status, observations, analysis reports, drawing proposals, diagnostics and approval requests.

## Display responsibilities
Show target identity and freshness; observation/evidence provenance; analysis findings with timeframe, confidence scale, candidate/confirmed status, conflicts and abstention; drawing proposals separately from executed drawings; operational health/readiness and blockers; exact human-approval parameters; and action postcondition results. Clearly distinguish proposed, pending, approved, executed, verified, failed and UNKNOWN states.

## Non-responsibilities
No analysis or confidence calculation, capability acceptance decision, object ownership inference, authorization, direct UI automation, persistence, or order management. Panels cannot create, modify or delete chart objects.

## Safety and clarity
No trading recommendation or buy/sell signal. Never present candidate zones as guaranteed. Never hide stale/unknown evidence or safety denial. Prohibited order actions are absent, not merely disabled. Approval UI is not a generic confirmation dialog: it shows exact action, target, parameters, evidence freshness and expiry, with explicit approve/deny choices.

## Performance and lifecycle
Panels use bounded queries, pagination and controlled refresh. Background updates cannot steal focus or block shutdown. Stale data is visibly labeled. Sensitive screenshot/OCR preview is access-controlled and redacted as required.

## Tests
View rendering for all verdict states; conflicting timeframes; stale evidence; denied/expired approval; unknown postcondition; no order controls; accessibility, localization, bounded refresh and privacy.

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