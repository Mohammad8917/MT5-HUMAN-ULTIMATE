# Email and Telegram Integration Requirements

**Status:** PLANNED — NOT IMPLEMENTED

## Email
Future use is limited to approved notifications and verified account-recovery messages. Provider selection, sender identity, delivery policy, anti-abuse controls, link expiry, and recovery threat model remain OPEN.

## Telegram
Future use is limited to opt-in notifications and explicitly approved bot interactions. Bot identity, command allowlist, user-to-account binding, authorization, privacy, and revocation behavior remain OPEN.

## Shared mandatory controls
- Explicit user opt-in and clear disconnect/revocation.
- Least-privilege access and secure secret storage.
- No secrets or personal tokens in source control, logs, screenshots, or diagnostics.
- Rate limiting, replay protection where applicable, auditability, and failure handling.
- No order placement, modification, closing, or other trading execution.
- No bypass of human confirmation or fail-closed safety rules.
- No assumption that email or Telegram proves account ownership without a verified recovery design.

## Delivery sequence
These integrations are deferred until after the core product has passed its required acceptance gates. They are architecture reservations only, not current product capabilities.
