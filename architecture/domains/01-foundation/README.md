# Foundation

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: انواع پایه، شناسه‌ها، نتیجه‌ها، خطاها و primitiveهای مستقل از دامنه. ممنوع: منطق تحلیل بازار، تعامل با MT5 یا دسترسی به زیرساخت.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.

---

# FND-030 — نمایه و مرز دامنه Foundation

**File:** `architecture/domains/01-foundation/README.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Architecture  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** APPROVED product policy in `04-platform` ADR-PLAT-001 (2026-12-18): minimum supported Python is 3.13; Python 3.12 is unsupported; each later stable minor is promoted only after its complete mandatory compatibility matrix passes. Runtime compatibility remains NOT PROVEN. Constitution §§4 and 19 remain inconsistent and must be harmonized by their owning documentation scope.

## 1. Single responsibility
معرفی دامنه، مسئولیت‌های دقیق، فایل‌های تحت مالکیت، روابط مجاز، exclusions، وضعیت و راهنمای navigation؛ حفظ متن فعلی و تکمیل آن.

## 2. Non-responsibilities
تبدیل README به منبع normative مستقل یا تکثیر کامل قانون اساسی.

## 3. Ownership and consumers
- Exclusive owner: Foundation Architecture.
- Allowed consumers: تمام دامنه‌ها، contributors و reviewers..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
اسناد normative و همین فایل‌های policy/architecture.

## 5. Forbidden dependencies and behaviors
ادعای implementation/acceptance بدون evidence، لینک شکسته یا تضاد با constitution.

## 6. Inputs and outputs
ورودی: metadata دامنه و اسناد مصوب. خروجی: index و navigation شفاف.

## 7. Contracts and invariants
ثبت owner، scope، consumers، dependencies، file inventory و status vocabulary.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
هیچ secret یا اطلاعات حساس در README.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
بدون runtime state؛ لینک‌ها باید پایدار و نسخه‌دار باشند.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§§1, 3, 14, 16, 22–23, 28, 40؛ CAP-QUAL-001؛ G-TRACE
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-QUAL-001, CAP-VAL-001

## 13. Capability traceability
link checks، inventory parity، owner/status consistency و normative-source references.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
Git commit، rendered markdown lint و link validation.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
مقایسه با documentation navigation در Django/CPython؛ قبولی: مرجع شروع دقیق، غیرمتناقض و قابل پیمایش.
Every evidence item identifies requirement/CAP, exact commit, build, configuration, dependency lock, environment, fixture/source identity, procedure, expected/actual result, artifact hash, timestamp and verifier.

## 16. Release gates
- Any mandatory safety invariant violation blocks release.
- Unresolved ownership, dependency, contract or traceability ambiguity remains OPEN/NOT PROVEN.
- No aggregate score or percentage overrides a failed mandatory gate.

## 17. Change control
- Changes require a scoped PR and owner review.
- Normative changes require an ADR and synchronized updates to affected documents and tests.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 18. Global benchmark comparison
This is a domain-specific comparison baseline, not a claim of ranking or equivalence. Acceptance requires measurable controls, reproducible tests and independent review.

## 19. Open decisions
- Resolve the Python minimum/supported-version conflict through one approved ADR and CI matrix.
- Approve exact tool versions, numeric quality thresholds and retention values where normative sources leave them OPEN.

## 20. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
