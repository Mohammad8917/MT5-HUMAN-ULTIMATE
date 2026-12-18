# Requirement Decomposition — Section 37: Future Multiplatform and Communications

- **Requirement ID:** APP-REQ-037
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 37
- **Owner:** Application architecture for stable client-facing contracts; future platform/integration owners are not yet assigned
- **Status:** PLANNED — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Current release:** BLOCKED only if current-phase boundaries are violated

## Future product requirements
Reserve architecture for:
- Installable/updatable Windows PC distribution.
- Installable Android client.
- Optional Telegram notifications/approved interactions.
- Optional Email notifications/workflows.
- Secure authentication and account/password recovery.
- Secure PC–Android communication if justified.

## Explicit non-authorization
No Android app, Telegram/Email service, account system, sync server, public API or password recovery flow is built or activated in the current phase. This requirement is architecture planning only; it creates no executable package, dependency, account, credential collection or external connection.

## Architecture constraints
Keep domain and MT5 analysis core independent from client frameworks. Direct MT5 window control remains a desktop/Windows capability; Android must not claim local control of a Windows window. Any future remote control must pass through an approved secure, auditable intermediary. Clients use versioned contracts; product logic is not duplicated. External integrations are opt-in, least-privilege, revocable and isolated. Secrets are never stored in plaintext.

## Future acceptance gates
Each future phase requires separate owner, ADR, threat model, data-flow/privacy review, explicit consent/opt-in, authentication/authorization, transport security, replay protection, device revocation where relevant, rate limiting, version compatibility, platform tests and owner approval. Account recovery must resist enumeration, phishing and session theft.

## Application responsibility
Keep current application contracts stable and client-neutral; do not prematurely implement future transports or platform services.

## Traceability
- **Normative:** Constitution Section 37 and Section 38; future roadmap in Section 40.
- **CAPs:** No current PH-01 CAP is marked PASS by this future reservation. CAP-QUAL-001/CAP-VAL-001 apply only to future validation when explicitly scoped.
- **Related files:** orchestration/application_orchestration_boundary.md and delivery/release_readiness_workflow.md.

**Disposition:** Planned architecture requirement only. NOT IMPLEMENTED; NOT ACCEPTED.