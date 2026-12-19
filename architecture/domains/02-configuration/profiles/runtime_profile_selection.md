# CFG-006 — انتخاب پروفایل اجرا

**File:** `architecture/domains/02-configuration/profiles/runtime_profile_selection.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Profiles  
**Consumers:** bootstrap، CI و application composition.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
انتخاب runtime profile معتبر مانند development/test/production با محدودیت‌های صریح و بدون کاهش safety controls.

## 2. Explicit exclusions
ساخت مسیر bypass برای production یا فعال‌سازی سفارش خودکار در هیچ profile.

## 3. Ownership and consumers
- Exclusive owner: Configuration Profiles.
- Allowed consumers: bootstrap، CI و application composition.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
validated deployment metadata و policy registry.

## 5. Forbidden dependencies and behaviors
debug backdoor، safety disable flag، profile auto-detection مبهم و test-only behavior در production.

## 6. Inputs and outputs
ورودی: explicit deployment profile و environment constraints. خروجی: immutable runtime policy snapshot.

## 7. Owned contract boundary

This file owns explicit deployment/runtime posture selection, not platform identity. A runtime profile cannot weaken any safety, privacy, authorization or evidence invariant; canonical profile IDs remain subject to approval.

**Selection-input availability blocker:** the current normative Configuration documents do not identify an approved source contract, stable input ID/key, trust classification or accountable producer for the explicit runtime-profile selection. CFG-010 also confirms that no product-specific field inventory is approved. The phrase "one explicit, registered input" is therefore a required future constraint, not an existing usable interface. Do not assume CLI, environment variable, configuration file, installer metadata, username, working directory or any other source; do not create a profile key or default by inference. The producer, source class, exact identifier, conflict behavior and provenance must be approved through the owning contracts/CFG-003/CFG-010 decisions before this resolver is implementable.

## 8. Error and uncertainty behavior
تمام profileها SAFE-001..SAFE-007 را حفظ می‌کنند؛ automated_order_execution=false و human_confirmation_required=true در همه حالات.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
profile در startup تثبیت می‌شود؛ تغییر نیازمند restart و audit record.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

The selected runtime profile is immutable for one application run and is pinned by profile ID, registry version and startup generation. Runtime consumers receive the same resolved policy snapshot; they cannot mutate or re-resolve it independently. Concurrent startup attempts must use the same explicit selection input or fail as a conflict. Profile changes require controlled shutdown/restart unless a separately approved CFG-007 transition explicitly permits them.

## 11. Lifecycle and resources

CFG-006 owns profile selection only and acquires no long-lived platform or secret-provider resource. The composition root resolves the profile before dependent services start and records the selected profile/version in safe diagnostics. Shutdown does not mutate the profile snapshot; it releases only resources owned by the dependent services.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §4 (Python compatibility) and §27 (configuration schema, immutable runtime config, reload and operational lifecycle).
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: resource lifecycle, cancellation, timeout, recovery and cleanup.
- CAP-QUAL-001: reproducible compatibility/CI and enforced architecture gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities, not direct configuration acceptance CAPs.

## 13. Required profile/lifecycle acceptance tests

### Runtime profile registry and acceptance contract

Runtime profiles describe deployment/test posture; they are distinct from platform profiles in CFG-005. Names such as development, test and production are illustrative until the owner approves a canonical registry.

**Binding behavior**
- A runtime profile must be selected through one explicit, registered input. There is no implicit detection from username, working directory, debug state or arbitrary environment variables.
- Missing, unknown or conflicting profile selection fails closed; the loader must not silently choose development or production.
- Every profile inherits the same non-negotiable safety invariants: automated order execution remains false, human confirmation remains required, and prohibited order actions remain denied.
- Profiles may tighten diagnostics, access or resource limits; no profile may weaken authorization, privacy, safety, evidence freshness or validation requirements.
- Test fixtures and test-only adapters must be impossible to activate accidentally in a production runtime.
- Profile definitions are immutable and versioned for the lifetime of a runtime session. A profile change requires controlled shutdown/restart unless CFG-007 has an approved, compatible transition.

**Registry requirements**
Each profile entry must define stable ID, purpose, permitted capabilities, prohibited capabilities, data/logging policy, resource budget, source policy, environment constraints, compatibility version, owner and test evidence. Any omitted mandatory field keeps that profile NOT APPROVED.

**Required acceptance assertions**
1. Unknown, absent or conflicting profile identifiers are rejected.
2. No profile can enable an order action, disable human confirmation or bypass G-SAFE.
3. Production cannot load test-only fixtures, credentials or adapters.
4. Profile changes cannot mutate an already-published runtime snapshot.
5. Every supported profile is tested against every supported platform combination it claims.
6. Diagnostics report profile ID/version but never expose secrets or protected user data.

**Open decisions:** canonical profile names, allowed feature matrix, deployment-specific budgets and the policy for selecting profiles in local/CI/installed environments.

## 14. Objective acceptance evidence

Acceptance requires the exact assertions in §13, a reviewed decision for every OPEN item, target/runtime compatibility evidence where applicable, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Until all mandatory evidence is present, Acceptance = NOT PROVEN and Release = BLOCKED.

## 15. Release gates
- Invalid or ambiguous mandatory configuration must never silently become a usable default.
- All profile combinations preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys are versioned; removals/renames require migration/deprecation policy.
- New source types or secret providers require dependency/security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison (non-ranking)

Compare the relevant practices with CPython's platform/version support discipline, Django's deployment configuration boundaries and Pydantic's typed immutable settings patterns. This is a domain-specific review rubric, not an equivalence or ranking claim. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions
- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve config file format, schema versioning, exact path policy, reload policy and numeric resource bounds where not already normative.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.


### Review status

**Specification:** Policy boundaries clarified; target-specific compatibility and unresolved decisions remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This section supersedes earlier generic policy and acceptance wording in this file.
