# Contracts

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: قراردادهای پایدار ورودی/خروجی و پیام‌های بین حوزه‌ها. ممنوع: پیاده‌سازی منطق تخصصی یا وابستگی به adapterهای اجرایی.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.

---

# CTR-035 — نمایه و مرز دامنه Contracts

**File:** `architecture/domains/03-contracts/README.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts Architecture  
**Consumers:** تمام ۱۸ دامنه، producers/consumers، architecture reviewers و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تکمیل README موجود با مالکیت قراردادهای عمومی، inventory فایل‌ها، schema/version policy، consumer obligations و مرز عدم پیاده‌سازی.

## 2. Explicit exclusions
پیاده‌سازی قراردادها، مالکیت adapterها یا تبدیل README به schema registry.

## 3. Ownership and consumers
- Exclusive owner: Contracts Architecture.
- Allowed consumers: تمام ۱۸ دامنه، producers/consumers، architecture reviewers و Validation..
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
اسناد normative، ownership matrix و فایل‌های CTR-001..034.

## 5. Forbidden dependencies
ادعای implementation/acceptance، schema duplicate یا تکرار متن normative متناقض.

## 6. Inputs and outputs
ورودی: contract inventory و ownership metadata. خروجی: navigation map و catalog summary.

## 7. Contract schema and invariants
README فقط index؛ هر قرارداد ID/owner/version/consumer/compatibility را در فایل خودش تعریف می‌کند.
- Field types, bounds, state transitions, timestamps and completion semantics must be explicit.
- No resource or operation may be treated as successful solely because no exception was observed.

## 8. Errors and uncertainty
هیچ payload حساس، credential یا sample secret در README.
- Preserve UNKNOWN, partial completion, timeout, cancellation and cleanup failure as distinct outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
بدون runtime state؛ لینک‌ها باید معتبر و نسخه‌دار باشند.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
§§3, 10, 16, 22–26, 28, 38–40؛ CAP-QUAL-001؛ G-TRACE
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- Cross-cutting gates: G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- Primary CAP links: CAP-QUAL-001, CAP-VAL-001.

## 13. Required tests
Git diff، rendered markdown، link-check report و commit SHA.
Include state-machine, fault-injection, concurrency, timeout, cancellation, leak, compatibility and negative-path tests as applicable.

## 14. Acceptance evidence
مقایسه با public API documentation discipline در FastAPI/Pydantic؛ قبولی: catalog دقیق و non-normative.
Evidence must bind to contract version/hash, exact commit/build/environment, target identity where relevant, test layer, expected/actual results, artifacts and verifier.

## 15. Release gates
- No unbounded task/resource lifetime or silent cleanup failure.
- UNKNOWN or stale prerequisites cannot become READY/SUCCESS.
- All mandatory consumers pass compatibility and fault tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
undefined
Compare lifecycle rigor with Python resource management, SQLAlchemy session lifecycle and OpenTelemetry runtime conventions as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
