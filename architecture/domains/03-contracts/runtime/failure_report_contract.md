# CTR-031 — قرارداد گزارش شکست runtime

**File:** `architecture/domains/03-contracts/runtime/failure_report_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، تمام resource-owning domains، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف failure report قابل ردیابی برای خطای runtime، partial completion، dependency failure، timeout و recovery.

## 2. Explicit exclusions
تولید log backend یا retry orchestration.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، تمام resource-owning domains، Observability و Validation..
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
domain error taxonomy، operation result، trace context و evidence reference.

## 5. Forbidden dependencies
گزارش failure با message آزاد، secrets/PII، علت حدسی یا ادعای recovery بدون verification.

## 6. Inputs and outputs
ورودی: failure event و operation context. خروجی: immutable FailureReport.

## 7. Contract schema and invariants
failure_id، operation_id، domain/component، error code، phase، occurred_at، dependency state، partial effects، recovery state و evidence refs.
- Field types, bounds, state transitions, timestamps and completion semantics must be explicit.
- No resource or operation may be treated as successful solely because no exception was observed.

## 8. Errors and uncertainty
cause unknown باید unknown بماند؛ partial state و recovery pending جدا ثبت شوند.
- Preserve UNKNOWN, partial completion, timeout, cancellation and cleanup failure as distinct outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
redaction، data minimization و audit scope.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
append-only reports؛ concurrent failure aggregation deterministic؛ cancellation distinct.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- Cross-cutting gates: G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- Primary CAP links: §§6, 8, 10, 25–27, 40؛ CAP-OPS-001؛ G-LIFECYCLE/G-PROVENANCE.

## 13. Required tests
fault injection، partial completion، chained causes، redaction، duplicate reports، cancellation/timeout و recovery-not-proven tests.
Include state-machine, fault-injection, concurrency, timeout, cancellation, leak, compatibility and negative-path tests as applicable.

## 14. Acceptance evidence
failure report artifact، trace IDs، exact commit/environment و post-recovery evidence.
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
مقایسه با structured error reporting در OpenTelemetry و FastAPI؛ قبولی: failure قابل بازسازی و recovery اثبات‌پذیر.
Compare lifecycle rigor with Python resource management, SQLAlchemy session lifecycle and OpenTelemetry runtime conventions as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
