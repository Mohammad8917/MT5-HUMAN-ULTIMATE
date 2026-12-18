# FND-001 — مرز Composition Root

**File:** `architecture/domains/01-foundation/architecture/composition_root_boundary.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Architecture  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** The conflict between Constitution §§4 and 19 and the requested Python >=3.13 baseline remains OPEN pending an approved ADR.

## 1. Single responsibility

تنها محل مجاز برای ساخت object graph و اتصال adapterها به portهای دامنه؛ wiring باید صریح، قطعی، قابل ممیزی و در startup قابل اعتبارسنجی باشد.

## 2. Explicit non-responsibilities

تعریف منطق دامنه، اجرای عملیات MT5، نگهداری state کسب‌وکار، کشف وابستگی در زمان اجرا یا service locator عمومی.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Architecture.
- **Allowed consumers:** bootstrap/application entrypoint و تست‌های معماری؛ هیچ دامنه‌ای نباید Composition Root را فراخوانی کند.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

قراردادهای عمومی و portهای مصوب، تنظیمات اعتبارسنجی‌شده، adapterهای concrete در لایه composition.

## 5. Forbidden dependencies and behaviors

internals دامنه‌ها، import معکوس از دامنه به composition، چرخه وابستگی، global mutable registry و wiring مخفی.

## 6. Inputs and outputs

ورودی: configuration معتبر و adapterهای ساخته‌شده. خروجی: application graph آماده یا خطای startup قطعی؛ startup ناقص نباید سرویس نیمه‌فعال عرضه کند.

## 7. Contracts and invariants

ثبت graph شامل interface-to-implementation mapping، scope/lifetime و مالک resource؛ قراردادها در 03-contracts تعریف می‌شوند.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

خطای ساخت dependency، تنظیمات ناسازگار، dependency مفقود و شکست initialization باید با context امن گزارش و startup را متوقف کنند.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

هیچ secret یا داده حساس در graph dump/log ثبت نشود؛ least privilege و allowlist adapterها الزامی است.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

مالک lifecycle ساخت/بستن resourceهای singleton و scoped؛ shutdown معکوس ترتیب ساخت، idempotent و cancellation-aware؛ thread-safety هر singleton مستند شود.

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

§§3, 16, 22, 23, 27, 28, 40؛ CAP-OPS-001؛ CAP-QUAL-001؛ G-LIFECYCLE؛ G-TRACE

## 13. Capability traceability

CAP-OPS-001, CAP-QUAL-001

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

تست graph کامل؛ تست نبود duplicate singleton؛ تست wiring اشتباه؛ تست fail startup برای dependency گم‌شده؛ تست shutdown و cleanup؛ تست ممنوعیت import از دامنه به composition.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

گزارش graph، نسخه config، commit/build، نتیجه architecture tests و lifecycle traces؛ هیچ runtime claim با unit test تنها پذیرفته نیست.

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

مقایسه با Django composition/configuration و FastAPI dependency wiring؛ معیار قبولی: wiring صریح، بدون service locator پنهان، startup fail-fast و lifecycle قابل‌آزمون.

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
