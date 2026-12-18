# Interaction

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: پنجره، focus، ماوس، صفحه‌کلید، مختصات و اجرای تعاملات مجاز با تأیید انسانی. ممنوع: هرگونه اقدام معاملاتی یا اجرای سفارش.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.


**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: پنجره، focus، ماوس، صفحه‌کلید، مختصات و اجرای تعاملات مجاز با تأیید انسانی. ممنوع: هرگونه اقدام معاملاتی یا اجرای سفارش.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.

## Domain ownership
05-interaction owns the bounded execution lifecycle for approved visual UI actions: target selection, focus requests, input dispatch, human confirmation handoff, cancellation, recovery coordination and post-action verification orchestration. 14-safety owns policy decisions and deny rules; 04-platform owns low-level OS adapters; 07-terminal owns terminal identity semantics; 06-observation owns capture evidence; 08-chart owns chart geometry; 13-drawing owns drawing-object semantics and ownership.

## Non-negotiable safety invariants
- Proposal is not authorization. Human confirmation must be explicit, scoped, fresh and recorded where required.
- The adapter receives only typed, allowlisted visual actions; arbitrary key sequences, scripts, macros and shell commands are not exposed.
- Prohibited trading/order actions are structurally absent and denied at policy boundary: buy, sell, close, modify, new order, one-click and equivalents.
- No MT5 Python API, MQL5 bridge, external market-data feed or hidden terminal interface.
- Every state-changing action is bounded to one operation and one verified target; no chained macro.
- After every state-changing action, obtain a fresh capture and verify the declared postcondition. UNKNOWN is not SUCCESS and blocks dependent actions.
- Unknown target, stale authorization, focus loss, timeout or ambiguous delivery fails closed. Never blind-retry a possibly delivered input.

## Dependency policy
Allowed: public contracts from 03-contracts; authorization decision from 14-safety; target identity from 07-terminal; geometry from 08-chart; platform adapter ports from 04-platform; evidence from 06-observation; drawing intent/ownership metadata from 13-drawing.
Forbidden: direct OS APIs in this domain; importing other domains' private implementations; market-analysis decisions; direct persistence schema access; order execution; UI actions originating from untrusted input without validation and authorization.

## CAP and normative traceability
Primary: CAP-INT-001 (authorized visual interaction), CAP-INT-002 (post-action visual verification). Related: CAP-OBS-001 target identity, CAP-OBS-002 fresh capture, CAP-OPS-001 lifecycle, CAP-QUAL-001 engineering quality, CAP-VAL-001 independent validation. Constitution §§1–3, 5–10, 17, 22–24, 26–30, 31–34, 40–41. CAP-TOOLS-003/CAP-DRAW-001 remain drawing-owned; this domain only transports approved UI operations.

## Required validation
Positive, negative, boundary, fault-injection and race tests on actual Windows/MT5. Test wrong target, focus theft, manual user intervention, modal dialogs, stale chart geometry, expired approval, duplicated/dropped input, timeout after possible delivery, missing/contradictory capture and shutdown mid-operation. Mock tests do not prove real MT5 behavior.

## Benchmark method
Review interaction boundary, explicit authorization, contracts, test isolation and telemetry against applicable practices in FastAPI/Pydantic, pytest, CPython and OpenTelemetry Python. Compare only relevant concerns; no ranking or parity claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Architecture review:** SPECIFICATION DRAFT; cross-domain contract/traceability audit remains required. Release BLOCKED.
