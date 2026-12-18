# FND-009 — ناورداهای مهندسی سراسری

**File:** `architecture/domains/01-foundation/principles/engineering_invariants.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Principles  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** Product policy is APPROVED by `ADR-PLAT-001` on branch `04-platform` (2026-12-18): minimum supported Python is 3.13; Python 3.12 is unsupported; later stable minors become supported only after the complete mandatory compatibility matrix passes. This policy decision is settled, but runtime compatibility remains NOT PROVEN. Constitution §§4 and 19 remain inconsistent and require correction by their owning documentation scope.

## 1. Single responsibility

تعریف فهرست invariantهای محصولی/مهندسی که در تمام configurationها و مسیرهای اجرایی باید برقرار بمانند.

## 2. Explicit non-responsibilities

تکرار invariantهای خصوصی هر domain یا پیاده‌سازی runtime enforcement.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Principles.
- **Allowed consumers:** تمام دامنه‌ها، contracts و validation.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

قانون اساسی، safety policy، CAP matrix و domain invariants مصوب.

## 5. Forbidden dependencies and behaviors

invariant مبهم، بدون owner/test، قابل دورزدن با alias/configuration یا استثنای پنهان.

## 6. Inputs and outputs

ورودی: الزام مصوب. خروجی: invariant ID، predicate، owner، enforcement points و test mapping.

## 7. Contracts and invariants

هر invariant دارای شناسه پایدار، scope، pre/postconditions و version است.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

SAFE invariants شامل منع سفارش، نیاز به تأیید انسانی، fail-closed و محافظت UNKNOWN ownership.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

invariantهای concurrent باید atomicity و race conditions را مشخص کنند.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

§§1–10, 16, 24, 26, 28, 35, 40, 41؛ G-SAFE؛ G-AUTH؛ G-OWNERSHIP

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

CAP-INT-001, CAP-INT-002, CAP-DRAW-001, CAP-QUAL-001, CAP-VAL-001

## 13. Capability traceability

property-based، mutation، config matrix، negative-path، race/fault injection و cross-layer enforcement tests.

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

invariant-to-test matrix، mutation report، CI evidence و target evidence در موارد runtime.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

هیچ invariant حیاتی فقط با unit test یک ماژول پذیرفته نمی‌شود.

Every evidence record must identify requirement/CAP, exact commit, build, configuration, dependency lock, environment, fixture/source identity, procedure, expected/actual result, artifact hash, timestamp and verifier.

## 16. Failure and release gates

- Any violation of a mandatory safety invariant blocks release.
- Any unresolved ownership, dependency, contract or traceability ambiguity remains OPEN/NOT PROVEN.
- No aggregate score or completion percentage can override a failed mandatory gate.

## 17. Change control

- Changes to this file require a scoped PR and review by the owner.
- Normative changes require an ADR and synchronized updates to affected traceability documents and tests.
- Do not modify `main` or merge a PR without explicit repository-owner approval.

## 18. Benchmark and professional quality bar


Benchmarking is domain-specific and evidence-based. These references are comparison baselines, not a claim of ranking or equivalence. Acceptance requires measurable controls, reproducible tests and independent review.

## 19. Open decisions

- Resolve Python minimum/supported-version policy through one approved ADR and CI matrix.
- Confirm exact tool versions, quality thresholds and evidence retention values where the normative sources leave them OPEN.
- Any additional open item must have an ID, owner, impact and decision condition.

## 20. Final status

**Specification status:** Drafted for review.  
**Implementation status:** NOT IMPLEMENTED.  
**Acceptance status:** NOT PROVEN.  
**Release status:** BLOCKED until all applicable mandatory gates pass.
