# FND-014 — ردیابی الزام اصول غیرقابل مذاکره

**File:** `architecture/domains/01-foundation/requirements/section-01-non-negotiable-engineering-principles/requirement.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Requirements Traceability  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** OPEN pending a single approved ADR reconciling Constitution §§4 and 19 with the requested minimum Python 3.13 and stable-future-version support.

## 1. Single responsibility
بازتاب دقیق و نسخه‌دار §1 قانون اساسی؛ نگاشت هر اصل به invariant، owner، enforcement point، test و evidence.

## 2. Non-responsibilities
تفسیر مجدد یا تضعیف §1 و تعریف اصل موازی.

## 3. Ownership and consumers
- Exclusive owner: Foundation Requirements Traceability.
- Allowed consumers: تمام دامنه‌ها و 18-validation..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
فقط متن §1 و change history مصوب.

## 5. Forbidden dependencies and behaviors
متن متناقض، الزام بدون ID، حذف اصل یا تغییر معنای normative.

## 6. Inputs and outputs
ورودی: §1 و commit مرجع. خروجی: requirement records و cross-referenceهای قابل‌ردیابی.

## 7. Contracts and invariants
هر الزام دارای ID، متن منبع، نسخه، priority، owner، acceptance predicate و test/evidence link است.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
تمام safety/security/privacy اصول مرتبط باید به enforcement و negative test متصل شوند.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
فایل فقط سند؛ state اجرایی ندارد.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§1؛ §§28, 40؛ CAP-QUAL-001؛ G-TRACE
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-QUAL-001, CAP-VAL-001

## 13. Capability traceability
source parity/link checks، ID uniqueness و requirement-to-test coverage.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
source SHA، line mapping، review record و trace matrix.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
قبولی: هیچ الزام بدون owner/test/evidence باقی نماند.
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
undefined
This is a domain-specific comparison baseline, not a claim of ranking or equivalence. Acceptance requires measurable controls, reproducible tests and independent review.

## 19. Open decisions
- Resolve the Python minimum/supported-version conflict through one approved ADR and CI matrix.
- Approve exact tool versions, numeric quality thresholds and retention values where normative sources leave them OPEN.

## 20. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
