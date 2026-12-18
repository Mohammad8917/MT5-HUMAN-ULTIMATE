# CFG-006 — انتخاب پروفایل اجرا

**File:** `architecture/domains/02-configuration/profiles/runtime_profile_selection.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Profiles  
**Consumers:** bootstrap، CI و application composition.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
انتخاب runtime profile معتبر مانند development/test/production با محدودیت‌های صریح و بدون کاهش safety controls.

## 2. Explicit exclusions
ساخت مسیر bypass برای production یا فعال‌سازی سفارش خودکار در هیچ profile.

## 3. Ownership and consumers
- Exclusive owner: Configuration Profiles.
- Allowed consumers: bootstrap، CI و application composition..
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
validated deployment metadata و policy registry.

## 5. Forbidden dependencies and behaviors
debug backdoor، safety disable flag، profile auto-detection مبهم و test-only behavior در production.

## 6. Inputs and outputs
ورودی: explicit deployment profile و environment constraints. خروجی: immutable runtime policy snapshot.

## 7. Configuration and data contracts
هر profile دارای purpose، allowed features، logging/privacy rules، resource limits و prohibited overrides است.
- Every field must define type, required/optional status, default, bounds, source precedence, mutability and sensitivity classification.
- Unknown or conflicting values must follow explicit policy; never silently coerce invalid input.

## 8. Error and uncertainty behavior
تمام profileها SAFE-001..SAFE-007 را حفظ می‌کنند؛ automated_order_execution=false و human_confirmation_required=true در همه حالات.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
profile در startup تثبیت می‌شود؛ تغییر نیازمند restart و audit record.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency
§§1–10, 24, 26, 35–40؛ G-SAFE؛ G-AUTH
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
profile ID، config hash، environment identity و CI matrix artifacts.
Also require malformed input, boundary values, deterministic resolution, immutable snapshot and error-redaction tests where applicable. No test may weaken safety policy.

## 14. Acceptance evidence
مقایسه با Django settings environments و secure deployment profiles؛ قبولی: هیچ profile مجاز به تضعیف safety نیست.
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
