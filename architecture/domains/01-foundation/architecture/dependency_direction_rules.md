# FND-002 — قواعد جهت وابستگی

**File:** `architecture/domains/01-foundation/architecture/dependency_direction_rules.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Architecture  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** The conflict between Constitution §§4 and 19 and the requested Python >=3.13 baseline remains OPEN pending an approved ADR.

## 1. Single responsibility

تعیین گراف جهت‌دار مجاز میان Foundation، Contracts، domain logic، adapters، application و presentation؛ وابستگی فقط به abstraction/contract پایدار در جهت مصوب.

## 2. Explicit non-responsibilities

تعریف الگوریتم‌های دامنه یا فهرست importهای داخلی هر package.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Architecture.
- **Allowed consumers:** تمام ۱۸ دامنه، CI architecture checks و بازبین معماری.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

قراردادهای پایدار و dependency policy مصوب؛ لایه‌های پایین‌تر فقط abstractionهای مجاز را می‌شناسند.

## 5. Forbidden dependencies and behaviors

cycle، dependency از domain به OS/UI/database، import از internals دامنه دیگر، optional dependency پنهان و dependency injection معکوس.

## 6. Inputs and outputs

ورودی: module graph و dependency declarations. خروجی: تصمیم allow/deny همراه مسیر cycle و owner.

## 7. Contracts and invariants

قواعد module/package boundary، public API و contract version؛ ممنوعیت دسترسی به private modules دامنه دیگر.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

cycle، dependency ممنوع، import غیرقابل resolve و boundary violation باید CI را fail کنند.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

کاهش attack surface با منع dependencyهای غیرضروری و کنترل supply chain؛ dependencyها pin و provenance داشته باشند.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

گراف باید deterministic ساخته شود؛ اجرای parallel architecture tests بدون state مشترک mutable.

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

§§3, 16, 22, 23, 26, 38, 39, 40؛ CAP-QUAL-001؛ G-TRACE

## 13. Capability traceability

CAP-QUAL-001, CAP-VAL-001

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

تست cycle detection؛ forbidden-import tests؛ public API boundary tests؛ dependency graph snapshot/review؛ تست conditional imports و optional extras.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

گراف ماشین‌خوان، گزارش violation، نسخه ابزار و commit SHA؛ نتیجه باید در CI قابل بازتولید باشد.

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

مقایسه با Django/SQLAlchemy package boundaries و Ruff static enforcement؛ قبولی یعنی cycle صفر و هر استثنا دارای ADR و expiry.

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
