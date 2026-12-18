# CFG-005 — حل پروفایل پلتفرم

**File:** `architecture/domains/02-configuration/profiles/platform_profile_resolution.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Profiles  
**Consumers:** platform adapter discovery و composition root.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
انتخاب platform capability profile بر اساس محیط واقعی شناسایی‌شده و policy مصوب؛ تمایز Windows فعلی از Android آینده.

## 2. Explicit exclusions
نصب/اجرای Android، فعال‌سازی قابلیت آینده یا حدس پلتفرم از نام کاربر/تنظیمات غیرقابل اعتماد.

## 3. Ownership and consumers
- Exclusive owner: Configuration Profiles.
- Allowed consumers: platform adapter discovery و composition root..
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
platform identity contract از 04-platform و explicit profile registry.

## 5. Forbidden dependencies and behaviors
profile انتخاب‌شده توسط config untrusted، fallback به قابلیت پشتیبانی‌نشده و platform-specific import در domain logic.

## 6. Inputs and outputs
ورودی: verified platform identity و profile registry. خروجی: platform profile سازگار یا unsupported/blocked.

## 7. Configuration and data contracts
profile باید OS family/version، capability set، compatibility range و status CURRENT/FUTURE/UNSUPPORTED داشته باشد.
- Every field must define type, required/optional status, default, bounds, source precedence, mutability and sensitivity classification.
- Unknown or conflicting values must follow explicit policy; never silently coerce invalid input.

## 8. Error and uncertainty behavior
platform-specific permissions و data handling صریح؛ Android آینده غیرفعال بماند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
profile immutable و در طول session versioned؛ تعویض platform نیازمند lifecycle restart.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency
§§4, 9, 16, 22, 27, 37–40؛ CAP-QUAL-001؛ G-IDENTITY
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
OS identity evidence، profile registry version، capability resolution report.
Also require malformed input, boundary values, deterministic resolution, immutable snapshot and error-redaction tests where applicable. No test may weaken safety policy.

## 14. Acceptance evidence
مقایسه با CPython platform support matrix؛ قبولی: پلتفرم بر اساس هویت واقعی و capability verification انتخاب شود.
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
