# CFG-011 — سیاست کلیدهای ناشناخته

**File:** `architecture/domains/02-configuration/validation/unknown_key_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Validation  
**Consumers:** configuration schema validator و migration tooling.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف رفتار برای کلیدهای config ناشناخته، typo، کلید deprecated و extension namespace؛ پیش‌فرض رد با پیام قابل اصلاح.

## 2. Explicit exclusions
نادیده‌گرفتن خاموش کلیدها یا پذیرش wildcard برای همه منابع.

## 3. Ownership and consumers
- Exclusive owner: Configuration Validation.
- Allowed consumers: configuration schema validator و migration tooling.
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
schema registry، deprecation metadata و explicit extension namespace.

## 5. Forbidden dependencies and behaviors
silently ignore، arbitrary extension، typo-as-valid، case ambiguity و unknown key override.

## 6. Inputs and outputs
ورودی: parsed keys و schema. خروجی: accepted/deprecated/rejected diagnostics با path و source.

## 7. Owned contract boundary

This file owns unknown, deprecated and extension-key behavior. Unknown application keys are rejected by default; extensions require an explicitly registered owner and schema. CFG-010 remains the only canonical field registry.

## 8. Error and uncertainty behavior
کلید ناشناخته نباید policy امنیتی را override کند؛ diagnostics مقادیر حساس را نمایش ندهد.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
validation deterministic و pure؛ بدون state mutation.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency

Unknown-key validation is a pure operation over an immutable parsed key set and one pinned CFG-010 schema/extension-registry version. Canonicalization rules are applied before collision detection; the validator never mutates keys or silently normalizes a collision into acceptance. Concurrent validations against the same registry version produce the same accepted/rejected key set and ordered diagnostics.

## 11. Lifecycle and resources

The validator creates no persistent resource and does not register extensions dynamically. Extension namespaces are loaded only from an approved, versioned registry before validation begins. Registry changes take effect only in a new schema/configuration generation; existing validation and published snapshots retain their pinned version. Unknown-key diagnostics are bounded and redacted.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 defines the product configuration boundary; §4 defines Python compatibility policy.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001 covers actual resource lifecycle, cancellation, timeout and cleanup.
- CAP-QUAL-001 covers reproducible CI, security/quality checks and enforced architecture boundaries.
- CAP-VAL-001 covers independent, commit-bound acceptance.
- PH-01 contains no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities and are not direct configuration acceptance CAPs.

## 13. Required security/validation tests

### Unknown-key decision and acceptance contract

**Default policy: reject unknown application configuration keys.** This is a fail-closed validation rule, not a configurable permissive mode.

**Input-boundary clarification (conformance with CFG-004)**
- This rejection policy applies to keys present in an explicitly supplied application configuration document/namespace that is being parsed and validated.
- It does not authorize enumeration or rejection of unrelated operating-system environment variables. CFG-004 permits inspection only of exact environment variable names registered for the active schema/profile; unregistered ambient variables are not configuration inputs.
- A supplied environment snapshot is filtered by the CFG-004/CFG-010 allowlist before application-field validation. A name presented as an application configuration field but absent from CFG-010 or an approved extension registry is rejected under this document.
- These rules do not create an environment prefix, variable name, allowlist entry or extension namespace; those remain subject to CFG-010 and the required owner-approved decisions.

**Binding behavior**
- A key is known only when present in the active, versioned CFG-010 registry or in an explicitly registered extension namespace with its own owner and schema.
- No wildcard extension namespace, arbitrary plugin key, silent ignore or typo correction is permitted.
- Deprecated keys must be registered with a deprecation version, replacement key (if any), warning/error transition and removal version. A deprecated key is not silently treated as its replacement.
- If both old and replacement keys are present, behavior is defined by a reviewed migration rule; absent such a rule, reject the conflict.
- Canonical key matching rules must be explicit. Case/Unicode-normalization collisions are rejected; the parser must not choose a winner based on input order.
- Unknown keys must never override a known key, safety invariant or protected policy.
- Extension namespaces are disabled unless an ADR registers the namespace, owner, schema, version and tests.

**Required acceptance assertions**
1. Every accepted key resolves to exactly one CFG-010 field or registered extension field.
2. A typo, unknown key, case collision, Unicode-normalization collision and unregistered namespace are rejected.
3. Reordering keys does not change validation outcome or diagnostic order.
4. Deprecated keys produce the exact registered transition behavior; simultaneous old/new keys without migration policy fail.
5. Unknown keys cannot influence resolved values or bypass safety constraints.
6. Error output identifies a safe key path and remediation but never echoes sensitive values.

**Open decisions:** canonical key character/normalization grammar; deterministic diagnostic ordering and tie-breakers (including how canonicalized paths and equal sort keys are ordered); deprecation support window; extension namespace registration policy; and registry ownership/integration for any future extension fields (whether every extension field must be represented in the CFG-010 canonical registry or a separately governed schema registry is permitted, including uniqueness, version pinning and compatibility rules). CFG-010 currently states that no extension registry is authorized by the normative sources; therefore no extension namespace or separate registry is active or implied. These decisions must be settled with CFG-010 and the 03-contracts error/schema envelope. Do not infer a diagnostic order from parser insertion order, source enumeration or implementation-specific mapping behavior.

## 14. Objective acceptance evidence

Acceptance requires every assertion in §13, an approved decision for all OPEN items, conformance with the canonical 03-contracts envelope, test artifacts bound to the exact commit/schema version, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Until all mandatory evidence is present, Acceptance = NOT PROVEN and Release = BLOCKED.

## 15. Release gates
- Invalid, ambiguous or unauthorized configuration must not become silently usable.
- All profiles preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys and schemas are versioned; removals/renames require migration/deprecation policy.
- New source types, secret providers or reload mechanisms require security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison (non-ranking)

Compare only the relevant practices with Pydantic's typed validation/error behavior, Django's deployment/security configuration boundaries and established secret-management principles. This is a domain-specific review rubric, not an equivalence or ranking claim. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions
- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve exact config format, schema versioning, path policy, reload policy and resource bounds where normative sources leave them OPEN.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.


### Review status

**Specification:** Contract and failure behavior clarified; provider/namespace decisions remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This section supersedes earlier generic policy and acceptance wording in this file.
