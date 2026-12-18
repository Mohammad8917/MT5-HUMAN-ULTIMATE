# FND-013 — سیاست شواهد راستی‌آزمایی

**File:** `architecture/domains/01-foundation/quality/verification_evidence_policy.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Quality  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** OPEN pending a single approved ADR reconciling Constitution §§4 and 19 with the requested minimum Python 3.13 and stable-future-version support.

## 1. Single responsibility
تعریف زنجیره provenance و قالب شواهد برای هر ادعای طراحی، تست، اجرا و پذیرش مستقل.

## 2. Non-responsibilities
تولید داده تست یا جایگزینی شواهد واقعی با screenshots ساختگی.

## 3. Ownership and consumers
- Exclusive owner: Foundation Quality.
- Allowed consumers: 18-validation، همه domain owners و release reviewers..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
CAP matrix، evidence contracts، CI artifacts و target runtime records.

## 5. Forbidden dependencies and behaviors
شاهد بدون commit، stale artifact، mock برای runtime claim، نبود hash/timestamp یا ادعای فراتر از scope آزمون.

## 6. Inputs and outputs
ورودی: test execution/observation. خروجی: evidence record با identity، provenance و verdict.

## 7. Contracts and invariants
record شامل requirement/CAP، commit، build, config, lock, environment, fixture hash, procedure, expected/actual, artifact hash, timestamp, verifier و layer.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
redaction، access control، retention و integrity hash اجباری؛ secrets حذف شوند.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
artifact writes atomic؛ concurrent writers با unique IDs و integrity checks.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§§6, 10, 12, 18, 21, 25, 26, 29, 40, 41؛ G-PROVENANCE؛ G-TRACE
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-QUAL-001, CAP-VAL-001 و تمام CAPهای مرتبط

## 13. Capability traceability
schema validation، hash verification، reproducibility، stale evidence rejection، scope/layer mismatch و independent reproduction.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
evidence bundle قابل ممیزی و مستقل، متصل به exact commit/build/environment.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
مقایسه با OpenTelemetry provenance و reproducible CI؛ قبولی: ادعاها قابل بازتولید و scope-accurate هستند.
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
