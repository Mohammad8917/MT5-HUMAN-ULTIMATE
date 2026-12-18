# Accessibility and Localization

- **Specification ID:** PRES-A11Y-001
- **Owner:** 17-presentation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define accessibility and localization requirements for all presentation surfaces, including readable status, keyboard operation, assistive-technology semantics, locale formatting and explicit display timezone.

## Accessibility requirements
Every actionable control has a stable accessible name, role, state and help text. Keyboard navigation and visible focus are mandatory; focus order is deterministic and focus is not stolen during monitoring updates. Color is never the sole carrier of meaning; status also uses text/icon/shape. Text scaling, contrast, screen-reader announcements and reduced-motion behavior are tested. Critical safety/approval prompts expose the exact action, target and parameters in accessible form.

## Localization and time
All user-facing strings are externalized with stable message keys and fallback locale. Numbers, dates and units use explicit locale formatting. Persisted instants remain UTC; presentation converts using an explicit IANA display timezone. Ambiguous/nonexistent local times are surfaced rather than guessed. Localized labels never alter action identifiers or safety policy.

## Privacy and safety
Do not expose secrets, account identifiers, raw OCR or sensitive screenshots in accessibility announcements, tooltips or logs. Prohibited order actions are not rendered as controls. Human approval cannot be preselected or implied by keyboard focus/default activation.

## Ownership and tests
Presentation owns accessibility semantics and formatting; domain/application own meaning and authorization. Test keyboard-only flows, screen reader labels, contrast, scaling, RTL/locales, DST display, focus retention and exact approval disclosure.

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