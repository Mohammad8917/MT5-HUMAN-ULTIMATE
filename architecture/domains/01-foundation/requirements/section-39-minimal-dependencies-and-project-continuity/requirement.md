# FND-029 — ردیابی حداقل وابستگی و تداوم پروژه

**File:** `architecture/domains/01-foundation/requirements/section-39-minimal-dependencies-and-project-continuity/requirement.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Requirements Traceability  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** OPEN pending a single approved ADR reconciling Constitution §§4 and 19 with requested minimum Python 3.13 and stable-future-version support.

## 1. Single responsibility
نگاشت §39 به dependency evaluation، lock, ownership، maintenance risk و project continuity.

## 2. Non-responsibilities
افزودن dependency صرفاً به دلیل محبوبیت یا convenience.

## 3. Ownership and consumers
- Exclusive owner: Foundation Requirements Traceability.
- Allowed consumers: تمام domains، maintainers و security/release owners..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
§39، dependency inventory و ADR.

## 5. Forbidden dependencies and behaviors
dependency بی‌مصرف، بدون owner، license مبهم، abandoned یا بدون جایگزین/exit plan.

## 6. Inputs and outputs
ورودی: dependency proposal. خروجی: decision record و approved dependency set.

## 7. Contracts and invariants
ثبت package/version/license/source/maintainer/risk/usage/alternatives/upgrade and removal plan.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
supply-chain scanning، pinning، hashes، provenance و vulnerability response.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
اثر dependency بر memory, threads, shutdown و platform support ارزیابی شود.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§39, §§5, 9, 26, 38–40؛ CAP-QUAL-001
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-QUAL-001, CAP-OPS-001, CAP-VAL-001

## 13. Capability traceability
unused dependency scan، lock reproducibility، license/security audit، import usage و upgrade compatibility.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
SBOM، lock hash، review و CI evidence.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
Python baseline conflict remains OPEN pending ADR; do not encode contradictory requires-python.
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
مقایسه با uv/CPython/Ruff؛ قبولی: هر dependency توجیه‌شده، pin‌شده و قابل حذف است.
This is a domain-specific comparison baseline, not a claim of ranking or equivalence. Acceptance requires measurable controls, reproducible tests and independent review.

## 19. Open decisions
- Resolve the Python minimum/supported-version conflict through one approved ADR and CI matrix.
- Approve exact tool versions, numeric quality thresholds and retention values where normative sources leave them OPEN.

## 20. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
