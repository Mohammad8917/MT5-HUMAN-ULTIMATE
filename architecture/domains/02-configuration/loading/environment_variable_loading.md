# CFG-004 — بارگذاری متغیرهای محیطی

**File:** `architecture/domains/02-configuration/loading/environment_variable_loading.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Loading  
**Consumers:** bootstrap و secret-reference resolver فقط از مسیرهای مصوب.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
خواندن environment variables فقط از نام‌های دقیقِ ثبت‌شده در allowlist مصوب CFG-010 و تبدیل type ایمن مطابق schema. تا زمان تصویب namespace/prefix و ثبت نام‌ها در CFG-010، هیچ نام محیطی برای محصول مجاز یا قابل فرض نیست؛ CFG-004 مالک اجرای مرز allowlist و تبدیل امن است.

## 2. Explicit exclusions
خواندن همه متغیرهای محیطی، افشای environment dump یا دریافت secrets به‌صورت loggable string.

## 3. Ownership and consumers
- Exclusive owner: Configuration Loading.
- Allowed consumers: bootstrap و secret-reference resolver فقط از مسیرهای مصوب.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
allowlisted variable names، schema converters و runtime environment port.

## 5. Forbidden dependencies and behaviors
ambient environment access در دامنه‌ها، arbitrary key injection، case collision، unbounded values و secret echo.

## 6. Inputs and outputs
ورودی: allowlist و environment snapshot. خروجی: typed config entries با source provenance یا validation errors.

## 7. Owned contract boundary

This file owns the environment-variable boundary only. No ambient reads are permitted; exact variable names and field mappings must be registered in CFG-010. The current normative sources do not approve a namespace or prefix.

## 8. Error and uncertainty behavior
هرگز environment کامل log نشود؛ secrets فقط از secure reference mechanism؛ sanitize error output.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
environment snapshot در startup capture شود؛ mutation محیط پس از شروع به‌صورت ضمنی اعمال نشود.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

Only the composition/bootstrap boundary may capture the minimal environment snapshot. CFG-004 receives that immutable snapshot and performs strict conversion against a pinned CFG-010 schema. It does not read or mutate the process environment during field conversion. Concurrent conversions operate on the same captured values and cannot observe later ambient environment changes; case-normalization collisions are detected before mapping.

## 11. Lifecycle and resources

The captured environment snapshot is operation-scoped and contains only allowlisted names. It is not persisted or emitted as a diagnostic dump. Conversion results and source provenance are retained only in the candidate configuration pipeline; secret values are replaced by opaque references before publication. No watcher or background polling is permitted.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 requires a single typed/validated schema, deterministic documented source handling, no secrets in sample config and immutable runtime configuration; §4 governs Python compatibility.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: lifecycle, cancellation, timeout, failure and cleanup at the actual loader/resource boundary.
- CAP-QUAL-001: reproducible build/CI and enforced architecture/quality gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. Do not invent one. CAP-INT-001/002 are interaction capabilities and are not direct Configuration CAPs.

## 13. Required file-specific tests

### Environment allowlist decision and acceptance contract

CFG-004 owns enforcement of the environment allowlist and strict conversion boundary. CFG-010 alone owns the canonical field-to-environment name mapping and approved variable-name registry. The current normative sources do not publish actual variable names or a namespace; therefore no environment variable is currently approved for product configuration, and this document MUST NOT invent a prefix, namespace or allowlist entry.

**Binding behavior**
- Configuration consumers MUST NOT read the ambient process environment directly. Only the composition/bootstrap boundary may capture an explicitly supplied, minimal environment snapshot.
- The loader may inspect only exact variable names registered for the active schema/profile. It must not enumerate, dump or forward the full process environment.
- Unregistered variables are not configuration inputs. Unknown-key policy applies to the explicitly supplied configuration namespace; unrelated operating-system variables must not be treated as application errors.
- Environment-to-field conversion is strict and schema-driven. No implicit boolean synonyms, numeric truncation, locale-dependent parsing or silent fallback.
- Preserve the distinction between absent, empty and explicit null where the field contract defines them.
- Environment variable names are case-sensitive at the contract level. On case-insensitive platforms, collisions after platform normalization MUST be detected and rejected rather than resolved by enumeration order.
- Secret values must not be copied into diagnostics, logs, telemetry or evidence. Prefer an approved opaque secret reference; no provider is assumed by this document.

**Required acceptance assertions**
1. An unregistered name cannot affect the resolved configuration.
2. A registered name maps to exactly one canonical field; duplicate/case-colliding mappings fail closed.
3. Wrong type, malformed value, overflow, whitespace ambiguity and invalid empty/null forms produce typed errors.
4. Reordering the supplied environment snapshot does not change resolution.
5. Tests prove that the full environment is never emitted to logs, errors, traces or test artifacts.
6. Every accepted value records its variable ID/source provenance without recording secret material.

**Open decisions:** exact variable names, namespace/prefix, supported value grammar and any per-platform normalization exception. These require the complete CFG-010 field registry and an approved ADR.

## 14. Objective acceptance evidence

Acceptance is based on the exact assertions in §13, a reviewed ADR for every unresolved policy, test output bound to the exact commit/schema version, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Any unresolved mandatory input, resource bound or source policy leaves Acceptance = NOT PROVEN and Release = BLOCKED.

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

Compare the relevant practices with Pydantic Settings (typed source parsing), Django (configuration lifecycle) and secure platform configuration patterns. This is a domain-specific review rubric, not a claim of equivalence or ranking. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions
- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve config file format, schema versioning, exact path policy, reload policy and numeric resource bounds where not already normative.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
