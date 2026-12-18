# CTR-033 — قرارداد آمادگی runtime

**File:** `architecture/domains/03-contracts/runtime/runtime_readiness_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، Platform، Terminal, Interaction و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف وضعیت readiness برای آغاز عملیات وابسته به پیش‌نیازهای محیط، هویت هدف، config، dependency و safety policy.

## 2. Explicit exclusions
راه‌اندازی خودکار terminal، دورزدن authorization یا گزارش آماده‌بودن بر اساس process alive.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، Platform، Terminal, Interaction و Validation..
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
health status، configuration snapshot، target identity و safety policy status.

## 5. Forbidden dependencies
readiness بدون identity verification، stale prerequisite، readiness = liveness یا bypass کردن human confirmation.

## 6. Inputs and outputs
ورودی: readiness probes و prerequisite states. خروجی: RuntimeReadiness با READY/DEGRADED/NOT_READY/UNKNOWN و reason list.

## 7. Contract schema and invariants
runtime ID، target identity generation، config generation، dependency statuses، policy version، observed_at و expiry.
- Field types, bounds, state transitions, timestamps and completion semantics must be explicit.
- No resource or operation may be treated as successful solely because no exception was observed.

## 8. Errors and uncertainty
unknown prerequisite => NOT_READY/UNKNOWN؛ stale identity/config یا conflicting probes مانع READY.
- Preserve UNKNOWN, partial completion, timeout, cancellation and cleanup failure as distinct outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
عدم افشای secrets و account data؛ readiness output sanitized.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
snapshot readiness coherent across generations؛ concurrent probe timeout و bounded fan-out.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- Cross-cutting gates: G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- Primary CAP links: §§8–10, 16, 24, 27, 35, 40؛ CAP-OBS-001/CAP-OPS-001/CAP-INT-001؛ G-IDENTITY/G-AUTH.

## 13. Required tests
identity missing/stale، dependency unavailable، config mismatch، safety disabled attempt، probe timeout، restart generation و readiness/liveness distinction tests.
Include state-machine, fault-injection, concurrency, timeout, cancellation, leak, compatibility and negative-path tests as applicable.

## 14. Acceptance evidence
readiness snapshot، target identity proof، config/policy versions و test evidence.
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
مقایسه با readiness semantics در FastAPI/Kubernetes-style probes؛ قبولی: readiness فقط با همه prerequisites verified.
Compare lifecycle rigor with Python resource management, SQLAlchemy session lifecycle and OpenTelemetry runtime conventions as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
