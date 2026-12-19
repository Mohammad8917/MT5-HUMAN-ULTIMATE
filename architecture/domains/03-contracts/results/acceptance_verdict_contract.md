# CTR-023 — قرارداد verdict پذیرش

**File:** `architecture/domains/03-contracts/results/acceptance_verdict_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Results  
**Consumers:** Validation، release governance، domain owners و reporting.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف verdict رسمی برای یک requirement/assertion/CAP در یک scope و commit مشخص؛ مستقل از operation outcome و progress.

## 2. Explicit exclusions
تبدیل درصد پیشرفت به PASS یا تأیید مستقل به‌جای validation owner.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Results.
- Allowed consumers: Validation، release governance، domain owners و reporting.
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
stable IDs، evidence references، requirement/CAP registry و timestamp.

## 5. Forbidden dependencies
statusهای غیرمجاز، aggregate percentage override، PASS بدون evidence یا NOT STARTED به‌عنوان verdict.

## 6. Inputs and outputs
ورودی: executed acceptance assertions و evidence records. خروجی: immutable AcceptanceVerdict.

## 7. Contract schema and invariants

CTR-023 is an acceptance decision, not a runtime OperationResult. One verdict is bound to one declared scope, exact commit and evidence set.

**Verdict enum:** PASS, FAIL, BLOCKED, OPEN, NOT_PROVEN, NOT_APPLICABLE.

Required fields:
- `verdict_id`: stable identity for this evaluation.
- `scope_type` and `scope_id`: exact requirement, assertion, contract, CAP or release scope.
- `verdict`: one value from the enum above.
- `source_revision`: exact normative source/requirement version.
- `target_commit`: exact commit under evaluation; no floating branch-name-only verdict.
- `schema/contract_versions`: exact versions evaluated.
- `evidence_refs`: one or more immutable references; PASS requires all mandatory evidence.
- `verifier_identity` and `verified_at`: independent reviewer identity reference and timezone-aware UTC instant.
- `rationale`: bounded explanation and explicit unresolved items.

NOT_APPLICABLE requires an explicit scope exclusion, rationale and authorized owner approval. It cannot waive a mandatory safety or Level 4 CAP. DEFERRED is a planning disposition, not an acceptance verdict, and must not be encoded as PASS or N/A.

Aggregation is gate-aware: any mandatory FAIL/BLOCKED/OPEN/NOT_PROVEN prevents the parent scope from PASS. Percentages, averages, branch-ahead counts or unrelated green CI cannot override a mandatory gate.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing evidence => NOT_PROVEN; unavailable prerequisite => BLOCKED; incomplete criteria/decision => OPEN; observed failed assertion => FAIL. PASS requires every applicable assertion and evidence item. N/A requires explicit approved scope rationale. DEFERRED belongs to roadmap state only.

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
- PH-01 G-TRACE and all applicable cross-capability gates.
- CAP-VAL-001 directly governs independent traceable acceptance; CAP-QUAL-001 supports reproducible CI/build evidence.
- CTR-024 operation outcomes and CTR-031 failure reports may be evidence inputs but are not themselves acceptance verdicts.

## 13. Required tests

1. Reject a verdict without exact scope, source revision and target commit.
2. PASS fails if any mandatory assertion/evidence reference is missing, stale or mismatched to the target commit.
3. FAIL/BLOCKED/OPEN/NOT_PROVEN remain distinct through aggregation.
4. A mandatory child verdict other than PASS prevents parent PASS.
5. N/A requires approved exclusion rationale and is rejected for mandatory safety/Level 4 CAPs.
6. DEFERRED cannot be serialized as an acceptance verdict.
7. Changing only a completion percentage or aggregate score cannot change a mandatory gate.
8. Verify evidence reference integrity, verifier identity and UTC timestamp.
9. Verdict records are append-only per evaluation; corrections create a superseding verdict with history.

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

Compare acceptance evidence discipline with established engineering release-gate practice. This is a review rubric, not a ranking claim; acceptance requires exact-scope, commit-bound, independent evidence and gate-aware aggregation.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
