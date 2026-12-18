# FND-012 — سیاست دروازه کیفیت

**File:** `architecture/domains/01-foundation/quality/quality_gate_policy.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Quality  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** OPEN pending a single approved ADR reconciling Constitution §§4 and 19 with the requested minimum Python 3.13 and stable-future-version support.

## 1. Single responsibility
تعریف quality gates اجباری، ترتیب اجرا، severity، blocking conditions و معیار pass/fail مستقل از درصد.

## 2. Non-responsibilities
اجرای تست‌های اختصاصی قابلیت یا تعیین thresholdهای بدون benchmark.

## 3. Ownership and consumers
- Exclusive owner: Foundation Quality.
- Allowed consumers: تمام دامنه‌ها، CI، release governance و validation..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
قانون اساسی، CAP matrix، security policy و benchmark plans.

## 5. Forbidden dependencies and behaviors
میانگین‌گیری برای پوشاندن blocker، skip پنهان، threshold حدسی یا release با mandatory CAP غیر-PASS.

## 6. Inputs and outputs
ورودی: commit/build/config/lock/test results. خروجی: gate verdict و دلایل machine-readable.

## 7. Contracts and invariants
هر gate شناسه، applicability، command/tool version، expected result و evidence schema دارد.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
SAST/dependency/license/secrets checks و ممنوعیت order execution در تمام مسیرها.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
resource/performance gates فقط پس از workload و hardware baseline مصوب.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§§5–9, 12, 26, 29, 39–41؛ CAP-QUAL-001؛ CAP-VAL-001
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-QUAL-001, CAP-VAL-001 و همه CAPهای mandatory

## 13. Capability traceability
Ruff، strict type checker، test suite، mutation، dependency audit، SAST، build/install و architecture tests؛ target acceptance جداگانه.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
CI run URL، immutable artifacts، tool versions، commit SHA و test inventory.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
مقایسه مستقیم با pytest/Ruff/uv و secure CI practices؛ قبولی: gates reproducible و non-bypassable.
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
