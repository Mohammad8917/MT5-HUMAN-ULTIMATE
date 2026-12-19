# CTR-032 — قرارداد چرخه عمر resource

**File:** `architecture/domains/03-contracts/runtime/resource_lifecycle_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Platform، Observation، Terminal، Persistence، Application و resource owners.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف مالکیت و state machine یک resource lease از acquire تا release/cleanup؛ مستقل از scheduler و work-item queue.

## 2. Explicit exclusions

ایجاد resource concrete، انتخاب thread/process pool یا تعیین زمان‌بندی work.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Platform، Observation، Terminal، Persistence، Application و resource owners.
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
bounded work، operation result، cancellation/deadline و stable identifiers.

## 5. Forbidden dependencies
resource بدون owner، implicit global, destructor-only cleanup، unbounded lifetime یا use-after-close.

## 6. Inputs and outputs
ورودی: resource acquisition intent و lifecycle policy. خروجی: resource lease/handle contract و close outcome.

## 7. Contract schema and invariants

CTR-032 governs a resource instance/lease. The work item using it is governed by CTR-025; global shutdown coordination is governed by CTR-034.

Required members:
- `resource_id`: stable resource identity.
- `owner_id`: exactly one domain/adapter owner responsible for acquire and release.
- `resource_kind`: registered resource type.
- `scope`: permitted consumer/operation scope.
- `generation`: identity generation to prevent stale-handle reuse.
- `acquired_at` and optional `lease_expires_at`: timezone-aware UTC instants.
- `state`: REQUESTED, ACQUIRED, IN_USE, CLOSING, CLOSED, FAILED or UNKNOWN.
- `close_reason` and `cleanup_result_ref`: required for terminal close/failure.
- `correlation_id`: diagnostic linkage only.

State transitions are monotonic: REQUESTED -> ACQUIRED -> IN_USE -> CLOSING -> CLOSED. Failure may occur at each stage and must preserve whether acquisition occurred and whether cleanup is proven. Double-close is idempotent. Use-after-close and stale generation are rejected. A resource handle is never serialized across domain boundaries; consumers receive a scoped lease/port reference.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Cleanup failure, lost close acknowledgement or process crash means resource state UNKNOWN until independently reconciled. No destructor-only cleanup, hidden global resource or silent conversion of close failure to CLOSED.

## 9. Security and privacy
resource permissions least privilege؛ handles/paths/credentials در diagnostics redacted.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
structured lifetime، deterministic release، cancellation-safe cleanup، concurrency ownership و no hidden daemon tasks.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 24–27, 35, 40; resource ownership and deterministic cleanup are mandatory.
- PH-01 G-IDENTITY, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- CAP-OPS-001 directly covers acquisition/use/release, timeout, cancellation and cleanup.
- CTR-025 owns task execution budget; CTR-032 owns resource lease/state; CTR-034 owns coordinated shutdown.

## 13. Required tests

1. Validate owner uniqueness and reject unowned resource acquisition.
2. Exercise every state transition, including acquisition failure, close failure and process-crash recovery.
3. Prove double-close is idempotent and use-after-close/stale-generation access is rejected.
4. Cancel during acquire, use and release; verify cleanup outcome is separately recorded.
5. Inject lost acknowledgement and cleanup exception; state must be UNKNOWN/FAILED, never falsely CLOSED.
6. Test concurrent access against the declared resource concurrency policy.
7. Prove no native handle/path/credential crosses public contract serialization.
8. Run target-level leak tests and bounded shutdown tests; numeric timeouts remain OPEN until measured.

## 14. Acceptance evidence
resource lifecycle traces، handle/task leak reports، fault injection and target evidence.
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

Compare resource ownership with Python context management, SQLAlchemy session/unit-of-work lifecycle and OpenTelemetry resource shutdown patterns. This is not a ranking claim; acceptance requires deterministic release and leak/fault evidence.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
