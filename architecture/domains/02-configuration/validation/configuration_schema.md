# CFG-010 — قرارداد schema تنظیمات

**File:** `architecture/domains/02-configuration/validation/configuration_schema.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Validation  
**Consumers:** file/env loaders، profile resolver و application composition.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** minimum-version and future stable-version matrix remain OPEN until one authoritative ADR and CI matrix are approved.

## 1. Single responsibility
تعریف schema versioned و typed برای تنظیمات محصول، constraints، defaults، sensitivity، mutability و migration policy.

## 2. Explicit exclusions
نگهداری runtime config state یا تفسیر semantics دامنه‌های بازار/تعامل.

## 3. Ownership and consumers
- Exclusive owner: Configuration Validation.
- Allowed consumers: file/env loaders، profile resolver و application composition..
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
schema primitives و common types از 03-contracts؛ field ownership در Configuration.

## 5. Forbidden dependencies and behaviors
untyped dict انتشار‌یافته به دامنه‌ها، implicit coercion، default بدون rationale، unknown field acceptance ناخواسته.

## 6. Inputs and outputs
ورودی: raw values و schema version. خروجی: typed validated immutable configuration model یا structured validation errors.

## 7. Contracts and invariants
هر field باید ID/name/type/bounds/default/source precedence/sensitivity/mutability/deprecation/owner داشته باشد؛ schema compatibility صریح.
- Schema and contract changes require versioning, compatibility analysis and review.
- No implicit default or fallback may weaken mandatory safety controls.

## 8. Error and uncertainty behavior
secret fields فقط opaque refs؛ sensitive fields redacted؛ bounds برای جلوگیری از resource exhaustion.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
schema immutable per version؛ migrations pure/deterministic و بدون side effects.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency
§§3–7, 16, 25–26, 38–40؛ G-PRIVACY؛ G-TRACE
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
schema version/hash، generated validation report، compatibility matrix و test evidence.
Also test malformed values, boundaries, deterministic output, immutability and failure redaction where relevant. Skipped/xfail/disabled tests do not pass a gate.

## 14. Acceptance evidence
مقایسه با Pydantic models و API schema discipline در FastAPI؛ قبولی: typed, versioned, deterministic schema.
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
