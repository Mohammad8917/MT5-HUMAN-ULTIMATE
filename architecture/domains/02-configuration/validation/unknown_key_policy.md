# CFG-011 — سیاست کلیدهای ناشناخته

**File:** `architecture/domains/02-configuration/validation/unknown_key_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Validation  
**Consumers:** configuration schema validator و migration tooling.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
تعریف رفتار برای کلیدهای config ناشناخته، typo، کلید deprecated و extension namespace؛ پیش‌فرض رد با پیام قابل اصلاح.

## 2. Explicit exclusions
نادیده‌گرفتن خاموش کلیدها یا پذیرش wildcard برای همه منابع.

## 3. Ownership and consumers
- Exclusive owner: Configuration Validation.
- Allowed consumers: configuration schema validator و migration tooling..
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
schema registry، deprecation metadata و explicit extension namespace.

## 5. Forbidden dependencies and behaviors
silently ignore، arbitrary extension، typo-as-valid، case ambiguity و unknown key override.

## 6. Inputs and outputs
ورودی: parsed keys و schema. خروجی: accepted/deprecated/rejected diagnostics با path و source.

## 7. Contracts and invariants
هر key status و lifecycle مشخص داشته باشد؛ extension namespace باید owner و schema مستقل داشته باشد.
- Schema and contract changes require versioning, compatibility analysis and review.
- No implicit default or fallback may weaken mandatory safety controls.

## 8. Error and uncertainty behavior
کلید ناشناخته نباید policy امنیتی را override کند؛ diagnostics مقادیر حساس را نمایش ندهد.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
validation deterministic و pure؛ بدون state mutation.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency
§§5, 7, 10, 26, 28, 38–40؛ G-PRIVACY؛ G-TRACE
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
sanitized diagnostics، schema version، config fixture hashes و CI report.
Also test malformed values, boundaries, deterministic output, immutability and failure redaction where relevant. Skipped/xfail/disabled tests do not pass a gate.

## 14. Acceptance evidence
مقایسه با Pydantic extra-field policies؛ قبولی: no silent ignore، strict defaults و extensionهای صریح.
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
