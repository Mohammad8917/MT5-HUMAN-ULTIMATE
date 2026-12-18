# CFG-001 — بارگذاری فایل تنظیمات

**File:** `architecture/domains/02-configuration/loading/configuration_file_loading.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Loading  
**Consumers:** bootstrap/configuration composition و validation؛ دامنه‌ها فقط snapshot معتبر را مصرف می‌کنند.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
خواندن فایل‌های تنظیمات از مسیرهای مصوب با محدودیت اندازه، encoding، نوع فایل و رفتار خطای قابل پیش‌بینی؛ بدون اجرای محتوا.

## 2. Explicit exclusions
تفسیر منطق دامنه، انتخاب ابزار MT5، تغییر تنظیمات سیستم‌عامل یا خواندن فایل از مسیر دلخواه کاربر بدون policy.

## 3. Ownership and consumers
- Exclusive owner: Configuration Loading.
- Allowed consumers: bootstrap/configuration composition و validation؛ دامنه‌ها فقط snapshot معتبر را مصرف می‌کنند..
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
filesystem port مصوب، configuration schema، مسیرهای allowlisted و file metadata.

## 5. Forbidden dependencies and behaviors
path traversal، اجرای YAML/JSON، arbitrary file access، import کد از config، symlink escape و fallback پنهان.

## 6. Inputs and outputs
ورودی: مسیرهای مصوب و محدودیت خواندن. خروجی: raw configuration document با source metadata یا typed load error.

## 7. Configuration and data contracts
encoding، schema version، source identity، byte limit و parser mode باید صریح باشند؛ parser امن و بدون object construction دلخواه.
- Every field must define type, required/optional status, default, bounds, source precedence, mutability and sensitivity classification.
- Unknown or conflicting values must follow explicit policy; never silently coerce invalid input.

## 8. Error and uncertainty behavior
مسیرها canonicalize و محدود شوند؛ محتوای فایل untrusted است؛ خطاها نباید مسیرهای حساس را افشا کنند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
خواندن فایل bounded؛ تغییر هم‌زمان فایل باید با snapshot/atomic read مدیریت شود؛ handleها بسته شوند.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency
§§3, 5–9, 25–26, 39–40؛ G-PRIVACY؛ G-LIFECYCLE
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
file hash، path policy ID، parser/version، timestamp، commit و test artifacts.
Also require malformed input, boundary values, deterministic resolution, immutable snapshot and error-redaction tests where applicable. No test may weaken safety policy.

## 14. Acceptance evidence
مقایسه با Django settings loading و Pydantic parsing؛ قبولی: parsing امن، bounded و بدون side effect.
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
