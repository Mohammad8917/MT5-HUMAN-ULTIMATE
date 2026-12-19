# CFG-008 — سیاست ارجاع به اسرار

**File:** `architecture/domains/02-configuration/secrets/secret_reference_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Secrets  
**Consumers:** secret provider adapter و مصرف‌کننده‌ای که مجوز نیاز دارد؛ نه تمام دامنه‌ها.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف مدل secret reference، منبع مجاز، resolve-at-use، redaction، rotation و حداقل دسترسی بدون ذخیره مقدار secret در config.

## 2. Explicit exclusions
نگهداری secret plaintext، مدیریت حساب MT5، password recovery یا ارسال secret به log/telemetry.

## 3. Ownership and consumers
- Exclusive owner: Configuration Secrets.
- Allowed consumers: secret provider adapter و مصرف‌کننده‌ای که مجوز نیاز دارد؛ نه تمام دامنه‌ها.
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
secret reference contract و approved OS credential store/provider interface.

## 5. Forbidden dependencies and behaviors
plaintext secret in repository/config, env dump, exception, screenshot, logs, telemetry, crash dump; implicit provider fallback.

## 6. Inputs and outputs
ورودی: opaque secret reference و caller purpose. خروجی: short-lived secret material یا typed denial/failure.

## 7. Owned contract boundary

This file owns opaque secret references, caller-scoped resolution and redaction. No concrete provider is approved; no plaintext or implicit fallback is permitted. Provider choice and authorization semantics require a security-reviewed ADR.

## 8. Error and uncertainty behavior
least privilege، caller authorization، audit without value، redaction و secure memory handling تا حد امکان.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
secret material short-lived؛ concurrent retrieval محدود؛ zeroization best-effort مستند؛ cancellation و disposal.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency

Secret resolution is caller-scoped and operation-scoped. The provider adapter must bind each request to an authenticated caller, purpose, secret reference and authorization decision. No secret value is placed in a shared configuration snapshot or process-global cache. Concurrent retrieval is bounded by the approved provider contract; cancellation and timeout are propagated without retrying an operation whose delivery/result is unknown.

## 11. Lifecycle and resources

Provider handles and temporary secret buffers are owned by the resolution operation and released on success, failure, timeout and cancellation. The system must not claim guaranteed memory zeroization unless the selected runtime/provider proves it. Secret material is exposed only for the minimum operation scope; expiry, rotation and revocation follow the approved provider ADR. No provider or fallback is currently approved.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 defines the product configuration boundary; §4 defines Python compatibility policy.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001 covers actual resource lifecycle, cancellation, timeout and cleanup.
- CAP-QUAL-001 covers reproducible CI, security/quality checks and enforced architecture boundaries.
- CAP-VAL-001 covers independent, commit-bound acceptance.
- PH-01 contains no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities and are not direct configuration acceptance CAPs.

## 13. Required security/validation tests

### Secret-provider decision and acceptance contract

**Provider decision:** No concrete secret provider is approved by the current normative documents. The phrase “approved OS credential store/provider interface” is a future boundary, not evidence that a provider exists or is selected. Provider ID, platform support, authorization model, timeout, expiry and rotation semantics remain OPEN pending a security-reviewed ADR.

**Binding behavior**
- Secret resolution is resolve-at-use: configuration loading may validate the reference's non-secret structure and bind its declared scope, but it MUST NOT retrieve or retain secret material merely to construct or publish a configuration snapshot. Actual material retrieval occurs only when an authorized consumer reaches the use boundary, under the authenticated caller, purpose and exact-scope checks above.
- Configuration stores only an opaque, versioned secret reference; plaintext secret material MUST NOT be serialized into configuration models, snapshots, persisted state, logs, screenshots, telemetry, exception text or test artifacts.
- Resolution is deny-by-default and bound to an authenticated caller identity, declared purpose, exact secret scope and approved provider.
- No implicit fallback to environment variables, plaintext files, embedded defaults, alternate providers or cached stale material.
- If the provider is unavailable, the reference is invalid/expired, caller authorization is absent, or the provider identity differs from the approved registry, return a typed failure and block the dependent capability.
- Secret material is exposed only for the minimum operation scope and shortest provider-approved lifetime. Copies and retention must be minimized; disposal/zeroization claims must reflect actual runtime guarantees, not be overstated.
- Rotation/revocation must invalidate future use according to the provider contract. A cached secret must not silently outlive its approved expiry/revocation semantics.
- Diagnostics may identify provider ID, reference ID and error class only when those identifiers are non-sensitive; never include secret values.

**Required acceptance assertions**
1. No secret plaintext appears in serialized config/snapshot, logs, errors, traces, crash artifacts or CI artifacts.
2. Unauthorized caller, wrong purpose/scope, unknown provider, missing reference, expired reference and provider outage all fail closed.
3. No fallback path is invoked after provider failure.
4. Rotation and revocation tests prove stale material cannot be reused beyond the approved contract.
5. Cancellation/timeout disposes temporary handles and prevents orphan retrieval tasks.
6. Tests use synthetic secrets only; evidence contains hashes/metadata, never actual secret values.

**Open decisions:** provider implementation(s), OS support, authentication/caller binding, timeout/expiry, rotation/revocation, memory handling and audit retention.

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
