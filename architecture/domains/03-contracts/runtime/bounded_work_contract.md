# CTR-025 — قرارداد کار محدود و کنترل‌شده

**File:** `architecture/domains/03-contracts/runtime/bounded_work_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، Platform، adapters و تمام resource owners.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف قرارداد یک work item محدود از نظر deadline، cancellation، concurrency، queue/resource budget و completion؛ مستقل از resource lease.

## 2. Explicit exclusions

پیاده‌سازی scheduler/thread pool، مالکیت OS resource یا هماهنگی global shutdown.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، Platform، adapters و تمام resource owners.
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
operation result، cancellation token، deadline/time primitives و resource limits.

## 5. Forbidden dependencies
unbounded queue, unbounded concurrency, detached task, retry forever یا blocking critical path.

## 6. Inputs and outputs
ورودی: work request و budget. خروجی: work handle و completion/cancel result.

## 7. Contract schema and invariants

CTR-025 governs one unit of work. It does not own the resources acquired by that work; those follow CTR-032. Application-wide graceful stop follows CTR-034.

Required members:
- `work_id` and `owner_id`: stable identity and accountable owner.
- `work_type`: registered work type, not arbitrary executable string.
- `issued_at`: timezone-aware UTC instant.
- `deadline_utc`: optional absolute UTC deadline for cross-process exchange.
- `budget`: bounded duration/attempt/concurrency/queue budget; runtime elapsed duration is measured monotonically.
- `cancellation_scope`: operation-local cancellation identity and propagation boundary.
- `idempotency_scope`: explicit key/scope/retention when duplicate execution is possible.
- `completion_ref`: CTR-024 OperationResult.
- `resource_lease_refs`: optional CTR-032 leases acquired by this work.
- `correlation_id`: diagnostic linkage only.

Work lifecycle: ACCEPTED -> RUNNING -> (SUCCEEDED | FAILED | PARTIAL | CANCELLED | TIMED_OUT | UNKNOWN). Invalid transitions are rejected. Cancellation is cooperative request; it does not prove that effects are absent. No detached task, unbounded retry or implicit queue is allowed.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Budget exhaustion, timeout, cancellation race, worker loss or unknown side effects must yield an explicit CTR-024 outcome. A timeout does not imply cancellation completed; an acknowledgement does not imply cleanup succeeded.

## 9. Security and privacy
least privilege per worker؛ task context نباید secret را ناخواسته propagate کند.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
bounded queue/concurrency؛ structured task lifetime؛ cancellation cooperative و shutdown deadline مشخص.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41; §27 requires lifecycle and bounded shutdown.
- PH-01 G-LIFECYCLE, G-PRIVACY and G-TRACE.
- CAP-OPS-001 directly covers bounded work, timeout/cancellation propagation and resource cleanup.
- CTR-025 owns work-item budget; CTR-032 owns resource lease; CTR-034 owns coordinated shutdown.

## 13. Required tests

1. Test every allowed work-state transition and reject illegal transitions.
2. Test queue and concurrency saturation; prove no unbounded growth and verify explicit backpressure/rejection behavior.
3. Test deadline expiry before start, during execution and during cleanup; distinguish timeout from cancellation completion.
4. Inject cancellation at every await/blocking boundary; prove propagation and no orphan task.
5. Inject worker crash, lost acknowledgement and partial side effects; map to PARTIAL/UNKNOWN rather than false success.
6. Verify idempotency key scope and duplicate behavior; no exactly-once claim.
7. Verify elapsed duration uses monotonic time and persisted timestamps use aware UTC.
8. Test shutdown interaction: no new work after shutdown begins; accepted work follows the approved drain/cancel policy.
9. Measure resource/queue ceilings on target workload; numeric values remain OPEN until approved.

## 14. Acceptance evidence
runtime metrics، task lifecycle traces، fault injection و target resource evidence.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare structured-concurrency and bounded-work principles with Python runtime/resource-management practice and OpenTelemetry lifecycle conventions. This is not a ranking claim; acceptance requires bounded queues, cancellation and fault evidence.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
