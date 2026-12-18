# CFG-002 — چرخه عمر تنظیمات

**File:** `architecture/domains/02-configuration/loading/configuration_lifecycle.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Lifecycle  
**Consumers:** composition root، application startup/shutdown و domain configuration consumers.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
تعریف چرخهٔ load→parse→validate→resolve→publish→retire و تضمین snapshot معتبر برای مصرف‌کنندگان.

## 2. Explicit exclusions
اجرای عملیات runtime، hot-reload دلخواه یا مدیریت lifecycle سرویس‌های دامنه.

## 3. Ownership and consumers
- Exclusive owner: Configuration Lifecycle.
- Allowed consumers: composition root، application startup/shutdown و domain configuration consumers..
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
validated configuration snapshot contract و lifecycle orchestration.

## 5. Forbidden dependencies and behaviors
مصرف تنظیمات نیمه‌اعتبارسنجی‌شده، global mutable config، reload وسط عملیات بدون versioning و mutation از مصرف‌کننده.

## 6. Inputs and outputs
ورودی: source documents و profile. خروجی: immutable versioned snapshot یا startup failure.

## 7. Configuration and data contracts
snapshot باید generation/version، source provenance، schema version و creation time داشته باشد.
- Every field must define type, required/optional status, default, bounds, source precedence, mutability and sensitivity classification.
- Unknown or conflicting values must follow explicit policy; never silently coerce invalid input.

## 8. Error and uncertainty behavior
مقادیر secret فقط reference؛ خطاهای config نباید value حساس را log کنند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
publish اتمیک؛ مصرف‌کنندگان snapshot ثابت می‌گیرند؛ retired snapshot تا پایان leaseهای مجاز زنده می‌ماند.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency
§§8–10, 16, 25–27, 39–40؛ G-LIFECYCLE؛ G-TRACE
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
snapshot metadata، lifecycle trace، config hash و exact environment/test report.
Also require malformed input, boundary values, deterministic resolution, immutable snapshot and error-redaction tests where applicable. No test may weaken safety policy.

## 14. Acceptance evidence
مقایسه با Django settings lifecycle و Pydantic Settings؛ قبولی: config immutable، versioned و lifecycle deterministic.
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
