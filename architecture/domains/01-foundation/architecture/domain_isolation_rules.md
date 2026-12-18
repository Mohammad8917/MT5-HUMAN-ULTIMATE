# FND-003 — ایزولاسیون دامنه‌ها

**File:** `architecture/domains/01-foundation/architecture/domain_isolation_rules.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Architecture  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** The conflict between Constitution §§4 and 19 and the requested Python >=3.13 baseline remains OPEN pending an approved ADR.

## 1. Single responsibility

تعریف مالکیت داده و رفتار، public API هر دامنه، دسترسی مصرف‌کنندگان و منع تغییر state داخلی دامنه دیگر.

## 2. Explicit non-responsibilities

تعیین schema جزئی همه قراردادها یا پیاده‌سازی enforcement در هر adapter.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Architecture.
- **Allowed consumers:** تمام دامنه‌ها، 03-contracts و 18-validation.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

public contracts، event/message schema و facadeهای مصوب.

## 5. Forbidden dependencies and behaviors

private module access، shared mutable model، database table ownership مشترک بدون قرارداد، bypass کردن application boundary.

## 6. Inputs and outputs

ورودی: درخواست مصرف‌کننده و public contract. خروجی: پاسخ/رویداد نسخه‌دار؛ state فقط در مالک دامنه تغییر می‌کند.

## 7. Contracts and invariants

قرارداد باید مالک، semantics، compatibility و error model داشته باشد؛ DTO مشترک فقط در 03-contracts.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

unknown owner، version mismatch، invalid contract و access violation باید fail-closed شوند.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

داده شخصی/حساس فقط با purpose limitation؛ domain logs نباید اطلاعات حساس دامنه دیگر را افشا کنند.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

state داخلی فقط در owner؛ تعامل concurrent از طریق contract و کنترل optimistic/versioning مشخص.

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

§§3, 16, 22, 23, 25, 38, 39, 40؛ CAP-QUAL-001؛ G-TRACE

## 13. Capability traceability

CAP-QUAL-001, CAP-DATA-001, CAP-VAL-001

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

تست ownership، public API، عدم import internals، عدم shared mutable state، compatibility و negative access.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

contract tests، dependency reports، schema versions و trace requirement-to-test.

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

مقایسه با Django apps و SQLAlchemy unit-of-work ownership؛ قبولی: state owner یکتا و public contracts قابل‌آزمون.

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
