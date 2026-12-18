# FND-008 — مرز قطعیت طراحی

**File:** `architecture/domains/01-foundation/principles/design_certainty_boundaries.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Principles  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** The conflict between Constitution §§4 and 19 and the requested Python >=3.13 baseline remains OPEN pending an approved ADR.

## 1. Single responsibility

تعریف تمایز fact، observed, inferred, assumed, unknown و decision pending؛ الزام به بیان confidence و منبع شواهد متناسب با ادعا.

## 2. Explicit non-responsibilities

تولید تحلیل بازار یا تبدیل احتمال به واقعیت.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Principles.
- **Allowed consumers:** تمام دامنه‌ها و reporting/validation.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

evidence provenance، typed result states و requirement status vocabulary.

## 5. Forbidden dependencies and behaviors

پرکردن داده گمشده، پنهان‌کردن ambiguity، confidence ساختگی یا ادعای runtime از mock.

## 6. Inputs and outputs

ورودی: داده/شواهد و روش استنتاج. خروجی: claim با certainty class، evidence reference و uncertainty.

## 7. Contracts and invariants

مدل claim باید source, timestamp, method, version, confidence semantics و uncertainty reason داشته باشد.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

در نبود شواهد کافی abstain؛ اطلاعات حساس در توضیح uncertainty افشا نشود.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

هیچ state مشترک mutable برای certainty؛ snapshot و provenance immutable.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

§§10, 11, 18, 30, 32, 40, 41؛ CAP-INTEL-001..004؛ G-PROVENANCE؛ G-TRACE

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

CAP-INTEL-001, CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004, CAP-VAL-001

## 13. Capability traceability

تست unknown propagation، contradictory evidence، stale evidence، calibration claims و عدم تبدیل inference به fact.

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

claim/evidence pair، corpus identity، method version و independent review.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

این سیاست باید در قراردادهای نتیجه enforce شود؛ صرف توضیح مستند کافی نیست.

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

undefined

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
