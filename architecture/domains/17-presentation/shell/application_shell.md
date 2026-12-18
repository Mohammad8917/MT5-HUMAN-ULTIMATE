# Application Shell

- **Specification ID:** PRES-SHELL-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the top-level presentation shell responsible for view composition, navigation frame, startup display state and controlled shutdown signaling through application contracts.

## Non-responsibilities
No runtime composition root, dependency wiring, process/window control, domain orchestration, database access, authorization policy or business logic. It does not launch or control MT5 implicitly.

## Responsibilities
Render application lifecycle/readiness status; host approved dashboard/panels; provide navigation and global accessibility affordances; route user intents through the input translation boundary; display degraded/failed states and recovery instructions; request graceful application shutdown through its public contract. Shell navigation must not alter domain state without a typed command.

## Startup and lifecycle
Show INITIALIZING until application readiness is reported; do not optimistically show READY. Handle DEGRADED/FAILED/STOPPING/STOPPED distinctly. On close, request cancellation/shutdown and present unresolved-operation status; do not force-kill resource owners or conceal UNKNOWN outcomes.

## Security
No secrets in UI state or crash output. Do not show credentials in logs or accessibility tree. No control that invokes prohibited order actions. All approval surfaces are separate, explicit and parameter-complete.

## Tests
Startup readiness states, failed initialization, navigation, keyboard accessibility, shutdown with active operation, repeated close, and proof no bypass path exists.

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