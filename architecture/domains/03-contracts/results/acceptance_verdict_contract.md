# CTR-023 — قرارداد verdict پذیرش

**File:** `architecture/domains/03-contracts/results/acceptance_verdict_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Results  
**Consumers:** Validation، release governance، domain owners و reporting.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف وضعیت رسمی پذیرش capability و assertion با تفکیک verdict از lifecycle progress.

## 2. Explicit exclusions
تبدیل درصد پیشرفت به PASS یا تأیید مستقل به‌جای validation owner.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Results.
- Allowed consumers: Validation، release governance، domain owners و reporting..
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
stable IDs، evidence references، requirement/CAP registry و timestamp.

## 5. Forbidden dependencies
statusهای غیرمجاز، aggregate percentage override، PASS بدون evidence یا NOT STARTED به‌عنوان verdict.

## 6. Inputs and outputs
ورودی: executed acceptance assertions و evidence records. خروجی: immutable AcceptanceVerdict.

## 7. Contract schema and invariants
verdict enum PASS/FAIL/BLOCKED/OPEN/NOT PROVEN/NOT APPLICABLE/DEFERRED؛ scope، commit، CAP IDs، evidence refs، verifier و timestamp.
- Field types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts are immutable value boundaries; state mutation remains in the owning domain.

## 8. Errors and uncertainty
missing evidence=NOT PROVEN؛ unavailable prerequisite=BLOCKED؛ incomplete criteria=OPEN؛ N/A requires explicit scope rationale and owner approval.
- Invalid, missing, stale or unverifiable data must not be coerced into success.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct.

## 9. Security and privacy
evidence access control، immutable audit trail، no sensitive payload duplication.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
verdict append-only per test run; concurrent verdict aggregation deterministic and mandatory-gate aware.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41 as applicable.
- Cross-cutting gates: G-LIFECYCLE, G-PRIVACY, G-PROVENANCE and G-TRACE.
- Primary CAP links: §§10, 12, 18, 21, 29, 40–41؛ CAP-VAL-001؛ G-TRACE.

## 13. Required tests
state vocabulary, no percentage override, evidence completeness, stale commit mismatch, N/A approval و aggregation rules tests.
Include schema, boundary, serialization, compatibility, negative-path, concurrency and fault-injection tests as applicable.

## 14. Acceptance evidence
signed/hashed verdict bundle، exact commit/build/environment، evidence references و independent verifier.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
مقایسه با acceptance/evidence discipline در پروژه‌های بزرگ؛ قبولی: no false PASS and no averaging away blockers.
Compare contract rigor with Pydantic/FastAPI, persistence boundaries with SQLAlchemy and runtime telemetry with OpenTelemetry as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
