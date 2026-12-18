# Application User Input Translation

- **Specification ID:** PRES-INPUT-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Translate explicit user gestures and form values into typed application commands/queries without deciding domain meaning or performing side effects directly.

## Input boundary
Each control maps to a finite, documented intent and validated parameter schema. Normalize UI-specific events into immutable request DTOs with operation/correlation IDs. Reject unknown action names, extra parameters, malformed values, stale selections and out-of-range values before dispatch.

## Allowlist and prohibitions
Permitted navigation intents may include switch_symbol, switch_timeframe, zoom_in, zoom_out and scroll when separately enabled by application policy. Other visual tool operations require their own typed contracts and authorization flow. Never expose or translate buy, sell, close, modify, new_order, one_click, aliases, hotkeys or generic arbitrary command strings. A UI event cannot create approval or bypass safety.

## Dispatch and output
Dispatch only through application public command/query contracts. Return accepted/rejected/pending status from the application; do not report completion before verified result. Duplicate click/replay handling is explicit per command idempotency contract. Cancellation is a separate explicit request.

## Security and privacy
Treat text fields, clipboard content, imported values and deep links as untrusted. No shell, SQL, path or executable strings are accepted. Avoid logging raw form values that may contain sensitive data.

## Tests
Positive mapping for each allowed intent; negative tests for unknown actions, aliases, injected command strings, stale approval and malformed parameters; prove no direct domain/adapter call from UI handlers.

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