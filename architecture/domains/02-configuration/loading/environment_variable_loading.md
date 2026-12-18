# CFG-004 — بارگذاری متغیرهای محیطی

**File:** `architecture/domains/02-configuration/loading/environment_variable_loading.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Loading  
**Consumers:** bootstrap و secret-reference resolver فقط از مسیرهای مصوب.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
خواندن environment variables فقط از allowlist با prefix/namespace مشخص و تبدیل type ایمن مطابق schema.

## 2. Explicit exclusions
خواندن همه متغیرهای محیطی، افشای environment dump یا دریافت secrets به‌صورت loggable string.

## 3. Ownership and consumers
- Exclusive owner: Configuration Loading.
- Allowed consumers: bootstrap و secret-reference resolver فقط از مسیرهای مصوب..
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
allowlisted variable names، schema converters و runtime environment port.

## 5. Forbidden dependencies and behaviors
ambient environment access در دامنه‌ها، arbitrary key injection، case collision، unbounded values و secret echo.

## 6. Inputs and outputs
ورودی: allowlist و environment snapshot. خروجی: typed config entries با source provenance یا validation errors.

## 7. Configuration and data contracts
نام‌گذاری، case sensitivity، parsing، empty/unset distinction و precedence باید مشخص باشد.
- Every field must define type, required/optional status, default, bounds, source precedence, mutability and sensitivity classification.
- Unknown or conflicting values must follow explicit policy; never silently coerce invalid input.

## 8. Error and uncertainty behavior
هرگز environment کامل log نشود؛ secrets فقط از secure reference mechanism؛ sanitize error output.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
environment snapshot در startup capture شود؛ mutation محیط پس از شروع به‌صورت ضمنی اعمال نشود.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency
§§5, 7, 9, 25–26, 39–40؛ G-PRIVACY
- Published configuration is immutable and generation-bound.
- Concurrent readers use a stable snapshot; updates are atomic and cannot mutate a snapshot already in use.

## 11. Lifecycle and resources
- Configuration is loaded and validated before dependent services start.
- Startup failure is fail-closed; shutdown releases file handles, watchers and subscriptions deterministically.
- Runtime reload is prohibited unless a separate approved policy defines atomic publication, rollback and consumer consistency.

## 12. Requirement and CAP traceability
- Engineering Constitution §§3–10, 16, 22–27, 37–40 as applicable.
- Cross-cutting gates: G-SAFE, G-PRIVACY, G-LIFECYCLE, G-TRACE.
- CAP links: CAP-QUAL-001 and CAP-OPS-001; safety-relevant profile rules also link CAP-INT-001/CAP-INT-002.

## 13. Required tests
allowlist version، sanitized source manifest، test transcript و config hash.
Also require malformed input, boundary values, deterministic resolution, immutable snapshot and error-redaction tests where applicable. No test may weaken safety policy.

## 14. Acceptance evidence
مقایسه با Pydantic Settings و secure Twelve-Factor practices؛ قبولی: no ambient reads و no secret leakage.
Evidence must bind to exact commit, build, schema/profile version, environment, source hash, test procedure, expected/actual result, artifact hash and verifier.

## 15. Release gates
- Invalid or ambiguous mandatory configuration must never silently become a usable default.
- All profile combinations preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys are versioned; removals/renames require migration/deprecation policy.
- New source types or secret providers require dependency/security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
undefined
Use Pydantic Settings, Django configuration and secure platform configuration as domain references; this is not a ranking claim. Pass requires deterministic, typed, auditable and secure behavior.

## 18. Open decisions
- Approve authoritative Python minimum/supported-version policy.
- Approve config file format, schema versioning, exact path policy, reload policy and numeric resource bounds where not already normative.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
