# CFG-008 — سیاست ارجاع به اسرار

**File:** `architecture/domains/02-configuration/secrets/secret_reference_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Secrets  
**Consumers:** secret provider adapter و مصرف‌کننده‌ای که مجوز نیاز دارد؛ نه تمام دامنه‌ها.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
تعریف مدل secret reference، منبع مجاز، resolve-at-use، redaction، rotation و حداقل دسترسی بدون ذخیره مقدار secret در config.

## 2. Explicit exclusions
نگهداری secret plaintext، مدیریت حساب MT5، password recovery یا ارسال secret به log/telemetry.

## 3. Ownership and consumers
- Exclusive owner: Configuration Secrets.
- Allowed consumers: secret provider adapter و مصرف‌کننده‌ای که مجوز نیاز دارد؛ نه تمام دامنه‌ها..
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
secret reference contract و approved OS credential store/provider interface.

## 5. Forbidden dependencies and behaviors
plaintext secret in repository/config, env dump, exception, screenshot, logs, telemetry, crash dump; implicit provider fallback.

## 6. Inputs and outputs
ورودی: opaque secret reference و caller purpose. خروجی: short-lived secret material یا typed denial/failure.

## 7. Contracts and invariants
reference شامل provider ID، key ID، scope، version/rotation metadata و expiry؛ مقدار secret خارج از config model نگهداری شود.
- Schema and contract changes require versioning, compatibility analysis and review.
- No implicit default or fallback may weaken mandatory safety controls.

## 8. Error and uncertainty behavior
least privilege، caller authorization، audit without value، redaction و secure memory handling تا حد امکان.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
secret material short-lived؛ concurrent retrieval محدود؛ zeroization best-effort مستند؛ cancellation و disposal.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency
§§7, 9, 10, 25–27, 39–40؛ G-PRIVACY؛ G-SAFE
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
sanitized audit events، provider/version identity، security test reports؛ هرگز secret value در evidence نباشد.
Also test malformed values, boundaries, deterministic output, immutability and failure redaction where relevant. Skipped/xfail/disabled tests do not pass a gate.

## 14. Acceptance evidence
مقایسه با Django secret management و secure credential-store patterns؛ قبولی: reference-only configuration و دسترسی حداقلی.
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
