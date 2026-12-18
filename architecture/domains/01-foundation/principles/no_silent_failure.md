# FND-011 — ممنوعیت شکست خاموش

**File:** `architecture/domains/01-foundation/principles/no_silent_failure.md`  
**Type:** Architecture / governance / requirement specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Principles  
**Review:** Initial draft; independent review required  
**Normative sources:** Engineering Constitution 2026; PH-01 Capability Acceptance Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python version decision:** OPEN pending a single approved ADR reconciling Constitution §§4 and 19 with the requested minimum Python 3.13 and stable-future-version support.

## 1. Single responsibility
الزام به گزارش هر شکست، partial completion، dropped event، skipped test و وضعیت نامعلوم با شناسه و context قابل ردیابی.

## 2. Non-responsibilities
انتخاب محل ذخیره‌سازی یا UI presentation گزارش.

## 3. Ownership and consumers
- Exclusive owner: Foundation Principles.
- Allowed consumers: تمام دامنه‌ها، observability، application و validation..
- Consumers use only this published specification and approved contracts.

## 4. Allowed dependencies
typed error model و observability contracts مصوب.

## 5. Forbidden dependencies and behaviors
except-pass، swallow exception، empty result به‌جای error، skip پنهان یا log بدون correlation.

## 6. Inputs and outputs
ورودی: failure/partial/unknown event. خروجی: نتیجهٔ صریح با classification و correlation context.

## 7. Contracts and invariants
error contract شامل code، category، safe message، cause chain، retryability و affected operation.
- Contract changes require versioning, compatibility analysis and review.
- Defaults must never weaken mandatory safety or acceptance rules.

## 8. Errors and uncertainty
عدم افشای secrets/PII؛ log injection prevention و redaction.
- Distinguish FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy
گزارش‌دهی thread-safe؛ queue overflow باید counter/alert داشته باشد.
- Apply least privilege, input validation, data minimization, safe logging and dependency provenance.
- Security exceptions require scoped, time-limited approval and cannot waive product safety invariants.

## 10. State ownership and concurrency
§§1, 6, 10, 26, 27, 40؛ G-LIFECYCLE؛ G-PROVENANCE
- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever applicable.

## 11. Lifecycle and resources
- Concrete runtime resources remain owned by their implementation domain/adapter.
- Initialization must be explicit; cleanup deterministic, idempotent and observable.
- Unbounded queues, tasks and retry loops are prohibited.

## 12. Requirement traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001

## 13. Capability traceability
swallowed exceptions، partial results، queue drops، cancellation، skipped/xfail visibility و correlation continuity tests.
These links do not assert acceptance. Every mandatory assertion requires PASS evidence at its required test layer.

## 14. Required tests
structured logs/traces، test reports، dropped-event metrics و fault-injection transcript.
Tests assert observable behavior and invariants. Silently skipped, xfailed, disabled or filtered tests fail the gate. Mocks do not prove OS/MT5 runtime behavior.

## 15. Acceptance evidence
مقایسه با OpenTelemetry Python و pytest reporting؛ قبولی: failure و partial state قابل مشاهده و قابل ردیابی است.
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
