# CTR-024 — قرارداد نتیجه عملیات

**File:** `architecture/domains/03-contracts/results/operation_result_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Results  
**Consumers:** تمام دامنه‌ها، Application، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف نتیجه نهایی یک operation اجرایی با وضعیت اثر جانبی، postcondition verification و عدم قطعیت؛ مستقل از acceptance verdict.

## 2. Explicit exclusions
اجرای عملیات، تصمیم retry خودکار یا پنهان‌کردن side effect.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Results.
- Allowed consumers: تمام دامنه‌ها، Application، Observability و Validation.
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
domain error taxonomy، stable IDs و evidence references.

## 5. Forbidden dependencies
boolean-only result، exception swallowing، partial success as success یا UNKNOWN as success.

## 6. Inputs and outputs
ورودی: operation execution outcome. خروجی: typed OperationResult.

## 7. Contract schema and invariants

CTR-024 reports what happened during one operation. It does not decide whether a capability or release is accepted; that is CTR-023.

Required fields:
- `operation_id`: stable operation identity.
- `contract_version`: schema version for this result.
- `status`: one of SUCCEEDED, REJECTED, FAILED, PARTIAL, CANCELLED, TIMED_OUT or UNKNOWN.
- `effect_state`: NONE, COMPLETE, PARTIAL or UNKNOWN.
- `started_at` and `finished_at`: timezone-aware UTC instants; elapsed duration is measured with a monotonic clock and is not substituted for wall-clock timestamps.
- `error_ref`: required for FAILED/TIMED_OUT where a classified error exists; references CTR-004.
- `value_ref`: optional typed result reference; never arbitrary object serialization.
- `postcondition_status`: VERIFIED, FAILED, NOT_REQUIRED or UNKNOWN.
- `postcondition_evidence_ref`: required when success depends on observable postconditions.
- `retry_hint`: informational only; never authorization to retry.
- `correlation_id`: causal linkage.

Status invariants:
- SUCCEEDED requires a known final state and VERIFIED postcondition whenever the operation contract requires one. For a mutating operation, effect_state must be COMPLETE; for a read-only operation, effect_state must be NONE. The contract must declare which case applies.
- REJECTED requires effect_state=NONE and proves execution did not begin.
- FAILED requires a known final state and no partial effect; if effects are partial, use PARTIAL; if effect state is unknown, use UNKNOWN.
- PARTIAL means some effects are known to have occurred but the declared completion condition was not met.
- CANCELLED is valid only when cancellation completed and the final effect state is known (NONE or PARTIAL); it never implies rollback.
- TIMED_OUT states deadline expiry and must still report effect_state; timeout does not imply no effect.
- UNKNOWN is mandatory whenever the final side-effect state or required postcondition cannot be verified.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing/stale evidence, contradictory postconditions or unknown effect state must not become SUCCEEDED. A retry hint cannot authorize replay; the operation owner must prove idempotency, current target state and a fresh deadline before any new attempt.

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

- Engineering Constitution §§8, 10, 16, 25–29, 38–41.
- PH-01 G-VERIFY, G-LIFECYCLE, G-PROVENANCE and G-TRACE where relevant.
- CAP-OPS-001 covers lifecycle, cancellation, timeout and recovery.
- CAP-INT-002 is relevant only when this result reports a visual interaction postcondition; it is not a generic result-contract CAP.
- CTR-004 owns error classification; CTR-031 owns failure report; CTR-023 owns acceptance verdict.

## 13. Required tests

1. Exhaustively test all seven statuses and all four effect states, including invalid combinations.
2. Assert SUCCEEDED cannot exist without required verified postconditions.
3. Assert REJECTED means no operation side effect began.
4. Inject cancellation before, during and after a side effect; classify CANCELLED only when final effect state is known, otherwise UNKNOWN.
5. Inject timeout with no effect, partial effect and unknown effect; preserve the exact effect state.
6. Inject missing/stale/contradictory postcondition evidence; prohibit false success.
7. Verify error_ref resolves to CTR-004 and does not duplicate raw exception data.
8. Test idempotency/replay and concurrency at the operation owner boundary; retry_hint alone must never trigger execution.
9. Verify UTC timestamps, monotonic elapsed duration and schema compatibility.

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

Compare result semantics with typed Result/Either patterns and FastAPI response contracts. This is not a ranking claim; acceptance requires exhaustive status/effect-state tests and no false success.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
