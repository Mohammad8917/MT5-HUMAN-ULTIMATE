# CFG-007 — سیاست snapshot و بارگذاری مجدد تنظیمات

**File:** `architecture/domains/02-configuration/runtime/runtime_configuration_reload_and_snapshot_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Runtime  
**Consumers:** composition root و تمام مصرف‌کنندگان snapshot.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
تعریف قواعد immutable snapshot، generation، atomic publication، سازگاری مصرف‌کنندگان و محدودیت reload در زمان اجرا.

## 2. Explicit exclusions
پیاده‌سازی watcher عمومی، تغییر state دامنه یا reload خودکار بدون تأیید سیاست.

## 3. Ownership and consumers
- Exclusive owner: Configuration Runtime.
- Allowed consumers: composition root و تمام مصرف‌کنندگان snapshot..
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
configuration lifecycle contract، validated config و lifecycle coordinator.

## 5. Forbidden dependencies and behaviors
mutate-in-place، reload جزئی غیراتمی، mixed-generation reads، publish پیش از validation و reload برای safety controls.

## 6. Inputs and outputs
ورودی: validated candidate config و current generation. خروجی: published immutable snapshot یا rejection با علت.

## 7. Contracts and invariants
هر snapshot شامل generation، schema version، source hashes، profile، created_at و compatibility status باشد؛ consumer lease semantics مشخص شود.
- Schema and contract changes require versioning, compatibility analysis and review.
- No implicit default or fallback may weaken mandatory safety controls.

## 8. Error and uncertainty behavior
مقادیر حساس در diff و snapshot diagnostics redact شوند؛ reload باید policy safety را حفظ کند.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
publish اتمیک؛ readers pin به generation؛ concurrent reload serialize یا reject؛ cancellation و shutdown watcher deterministic.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency
§§8–10, 25–27, 38–40؛ G-LIFECYCLE؛ G-PRIVACY؛ G-SAFE
- Published configuration and diagnostics are immutable snapshots.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Configuration validation precedes dependent component startup.
- Cleanup is deterministic, idempotent and observable; no unbounded watcher/task/retry loop.
- Reload behavior is disabled unless an approved atomic snapshot policy explicitly enables it.

## 12. Requirement and CAP traceability
- Engineering Constitution §§3–10, 16, 22–27, 37–40 as applicable.
- Cross-cutting gates: G-SAFE, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- Primary CAPs: CAP-QUAL-001 and CAP-OPS-001; secret/security controls additionally support applicable safety CAPs.

## 13. Required tests
snapshot hashes، generation transition trace، concurrency test results و target lifecycle evidence.
Also test malformed values, boundaries, deterministic output, immutability and failure redaction where relevant. Skipped/xfail/disabled tests do not pass a gate.

## 14. Acceptance evidence
مقایسه با immutable settings patterns در Pydantic و lifecycle در Django؛ قبولی: هیچ consumer snapshot نیمه‌کاره یا mixed generation نبیند.
Evidence must bind to exact commit, build, schema/profile version, environment, source hash, procedure, expected/actual result, artifact hash and verifier.

## 15. Release gates
- Invalid, ambiguous or unauthorized configuration must not become silently usable.
- All profiles preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys and schemas are versioned; removals/renames require migration/deprecation policy.
- New source types, secret providers or reload mechanisms require security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
undefined
This is a domain-specific comparison baseline, not a ranking claim. Pass requires deterministic, typed, auditable, secure behavior and independent review.

## 18. Open decisions
- Approve authoritative Python minimum/supported-version policy.
- Approve exact config format, schema versioning, path policy, reload policy and resource bounds where normative sources leave them OPEN.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
