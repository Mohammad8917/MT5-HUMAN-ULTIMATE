# CTR-024 — قرارداد نتیجه عملیات

**File:** `architecture/domains/03-contracts/results/operation_result_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Results  
**Consumers:** تمام دامنه‌ها، Application، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف result type یکنواخت برای موفقیت، شکست، partial completion، cancellation و outcome نامعلوم در operationهای دامنه‌ای.

## 2. Explicit exclusions
اجرای عملیات، تصمیم retry خودکار یا پنهان‌کردن side effect.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Results.
- Allowed consumers: تمام دامنه‌ها، Application، Observability و Validation..
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
domain error taxonomy، stable IDs و evidence references.

## 5. Forbidden dependencies
boolean-only result، exception swallowing، partial success as success یا UNKNOWN as success.

## 6. Inputs and outputs
ورودی: operation execution outcome. خروجی: typed OperationResult.

## 7. Contract schema and invariants
operation_id، status، value/reference، error، started/finished timestamps، partial effects، postcondition evidence و retryability hint.
- Field types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts are immutable value boundaries; state mutation remains in the owning domain.

## 8. Errors and uncertainty
UNKNOWN outcome distinct؛ retryable فقط hint؛ partial effects و rollback status باید explicit باشند.
- Invalid, missing, stale or unverifiable data must not be coerced into success.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct.

## 9. Security and privacy
safe result serialization و redaction؛ no credentials/secret payload.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
immutable result; operation correlation and idempotency scope explicit.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41 as applicable.
- Cross-cutting gates: G-LIFECYCLE, G-PRIVACY, G-PROVENANCE and G-TRACE.
- Primary CAP links: §§6, 8, 10, 24–27, 30, 40؛ CAP-OPS-001/CAP-INT-002؛ G-VERIFY/G-LIFECYCLE.

## 13. Required tests
success/failure/partial/cancel/timeout/unknown matrix، serialization، no silent success، idempotency و postcondition tests.
Include schema, boundary, serialization, compatibility, negative-path, concurrency and fault-injection tests as applicable.

## 14. Acceptance evidence
operation trace، before/after evidence، error record و exact commit/environment.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
مقایسه با Result/Either patterns و FastAPI response contracts؛ قبولی: outcome unambiguous and verifiable.
Compare contract rigor with Pydantic/FastAPI, persistence boundaries with SQLAlchemy and runtime telemetry with OpenTelemetry as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
