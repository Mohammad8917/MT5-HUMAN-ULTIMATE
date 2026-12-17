# External Integrations

**Status:** PLANNED — NOT IMPLEMENTED

## Responsibility
Own explicitly approved connections to external communication and account-recovery services through isolated, least-privilege adapters.

## Planned capabilities
- Email: notification delivery and approved account-recovery workflows.
- Telegram: bot-based notifications and explicitly authorized user interactions.
- Account recovery: secure recovery orchestration, with email or another verified channel only after a threat-model and policy review.

## Security boundaries
- Integrations are optional and must not be required for core local chart observation.
- No credentials, bot tokens, email passwords, recovery codes, or secrets may be committed to the repository.
- Use scoped credentials, secure secret storage, revocation, audit events, rate limits, and abuse protection.
- Never expose MT5 credentials or enable trading actions through a messaging integration.
- Telegram commands and email links must not bypass human confirmation or safety policy.
- External service failure must not disable local safety controls.

## Separation
- Email and Telegram adapters must be independently replaceable.
- Shared contracts belong in the contracts domain; orchestration belongs in the application domain.
- This area owns integration boundaries, not the core analysis or MT5 interaction logic.

No provider has been connected and no integration has been implemented.
