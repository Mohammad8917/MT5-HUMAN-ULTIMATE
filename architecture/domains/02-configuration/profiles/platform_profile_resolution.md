# CFG-005 — حل پروفایل پلتفرم

**File:** `architecture/domains/02-configuration/profiles/platform_profile_resolution.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Profiles  
**Consumers:** platform adapter discovery و composition root.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
انتخاب platform capability profile بر اساس محیط واقعی شناسایی‌شده و policy مصوب؛ تمایز Windows فعلی از Android آینده.

## 2. Explicit exclusions
نصب/اجرای Android، فعال‌سازی قابلیت آینده یا حدس پلتفرم از نام کاربر/تنظیمات غیرقابل اعتماد.

## 3. Ownership and consumers
- Exclusive owner: Configuration Profiles.
- Allowed consumers: platform adapter discovery و composition root.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
platform identity contract از 04-platform و explicit profile registry.

## 5. Forbidden dependencies and behaviors
profile انتخاب‌شده توسط config untrusted، fallback به قابلیت پشتیبانی‌نشده و platform-specific import در domain logic.

## 6. Inputs and outputs
ورودی: verified platform identity و profile registry. خروجی: platform profile سازگار یا unsupported/blocked.

## 7. Owned contract boundary

Platform identity is intended to be supplied by the verified contract owned by 04-platform. This file owns compatibility-profile resolution only; it cannot claim an OS/build/runtime combination as supported without target evidence.

**Upstream contract availability blocker (verified on branch `02-configuration`):** the inspected `04-platform` domain index defines only a high-level ownership boundary. The platform identity/compatibility documents present in its tree, including `compatibility/python_runtime_compatibility.md`, `compatibility/windows_version_support_policy.md`, `windows/desktop_session_constraints.md` and the platform requirement stubs, are zero-byte files; no canonical verified platform-identity schema, evidence fields, freshness/generation semantics or identity failure contract is available for review. Consequently CFG-005's input is a referenced future contract, not a currently verifiable interface. Do not infer identity fields from OS APIs, invent a local identity payload, or treat a detected OS name as verified identity. 04-platform must publish and approve the contract in its owning branch before CFG-005 can be made implementable or accepted.

## 8. Error and uncertainty behavior
platform-specific permissions و data handling صریح؛ Android آینده غیرفعال بماند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
profile immutable و در طول session versioned؛ تعویض platform نیازمند lifecycle restart.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

Profile resolution consumes one immutable verified platform-identity snapshot and one pinned, versioned profile registry. The resolver is deterministic and side-effect free. It cannot refresh or mutate OS identity while resolving; a platform identity generation change invalidates the candidate and requires a new resolution attempt. Concurrent consumers receive the same profile ID, registry version and compatibility verdict for the same evidence tuple.

## 11. Lifecycle and resources

The selected profile is bound to the application startup generation. A profile change or platform identity change requires controlled restart; this file does not implement hot switching. No platform handles, watchers or native resources are owned by the resolver. Missing or stale compatibility evidence keeps the profile UNSUPPORTED/NOT PROVEN.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §4 (Python compatibility) and §27 (configuration schema, immutable runtime config, reload and operational lifecycle).
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: resource lifecycle, cancellation, timeout, recovery and cleanup.
- CAP-QUAL-001: reproducible compatibility/CI and enforced architecture gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities, not direct configuration acceptance CAPs.

## 13. Required profile/lifecycle acceptance tests

### Platform profile registry and acceptance contract

**Current target boundary**
- Windows is the primary runtime environment for MT5 UI interaction. A Windows profile is not considered supported merely because the operating system is detected; its exact supported OS builds, Python versions, display/session conditions and required native dependencies must be listed in a verified compatibility matrix.
- Android is future-reserved and MUST remain disabled. This domain must not select or activate an Android runtime profile in the current product phase.
- Linux/macOS may be claimed only for individually named capabilities whose adapters and complete support matrix have passed; they are not assumed to support MT5 UI interaction.
- Platform identity must come from the verified platform identity contract owned by 04-platform, not from a user-supplied configuration string. Configuration may select only among profiles compatible with that verified identity.

**Registry requirements**
Each profile row must identify: stable profile ID, OS family, exact supported OS/build range, Python support range, architecture, display/session prerequisites, native dependency versions, enabled capability IDs, prohibited capabilities, evidence references, lifecycle status (CURRENT/FUTURE/UNSUPPORTED) and owner. No row may claim CURRENT without target evidence.

**Required acceptance assertions**
1. A forged or mismatched configured platform cannot override observed platform identity.
2. Unknown OS/build, missing required native dependency or unsupported display/session state yields UNSUPPORTED/BLOCKED; no fallback to a broader profile.
3. Every CURRENT row has passing install/build/test/native-target evidence for every declared version combination.
4. Android selection is rejected in the current phase.
5. Linux/macOS claims are capability-scoped and do not imply MT5 UI support.
6. Profile resolution is deterministic and records the identity evidence and registry version.

**Open decisions:** exact Windows build matrix, Python combinations, native dependency versions, display/session matrix and future-platform acceptance evidence. Do not invent compatibility ranges.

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
