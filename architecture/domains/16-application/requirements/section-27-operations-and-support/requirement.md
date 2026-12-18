# Requirement Decomposition — Section 27: Operations and Support

- **Requirement ID:** APP-REQ-027
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 27
- **Owner:** Application for operational coordination; resource-owning domains for actual lifecycle and diagnostics
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Requirements
- Configuration is typed, schema-validated and immutable at runtime; precedence is deterministic and documented.
- Secrets are excluded from sample config and diagnostic output.
- Lifecycle explicitly represents start, ready, running, stopping, stopped and failed states.
- Shutdown releases capture loops, event subscriptions, workers, connections and temporary files through their owners.
- After crash/timeout, stale approval or coordinates are never reused.
- Windows is the primary MT5 UI target; native tests run on actual Windows. Linux/macOS support is declared only for capabilities with proven adapters and matrix evidence.
- Tesseract/native dependencies have explicit version, path, language and health checks.
- Backup carries schema version and integrity metadata; restore is tested in a clean environment.
- Retention/deletion is configurable, enforced and auditable.
- Release rollback is compatible with schema/migration policy.

## Application responsibility
Coordinate lifecycle, degraded mode, recovery, diagnostics, support reports and operational status. Do not own native process/window, OCR, database or filesystem adapter behavior.

## Failure rules
Missing health signals are UNKNOWN; no optimistic readiness. Failed cleanup remains visible. Crash recovery classifies pending actions UNKNOWN where completion cannot be proven. Diagnostic/export failures never weaken privacy or safety.

## Acceptance criteria
Real Windows tests for MT5-dependent behavior; dependency health/version checks; deterministic shutdown; restart/recovery fault tests; backup/restore integrity; retention and deletion evidence; redacted support bundles; migration-compatible rollback.

## Traceability
- **Normative:** Constitution Section 27; Sections 9, 25, 28 and 40 where applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001, CAP-QUAL-001, CAP-VAL-001.
- **Contracts:** CT-ENG-001, CT-DATA-001, CT-016, CT-032, CT-033, CT-034 and diagnostic/log/trace contracts from 03-contracts.
- **Related files:** operations/*, observability/*, lifecycle/capability_lifecycle_states.md and workflows/recovery_workflow.md.

**Disposition:** Requirement specification only; implementation and acceptance NOT PROVEN.