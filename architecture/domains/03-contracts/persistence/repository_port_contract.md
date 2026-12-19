# CTR-022 — قرارداد port مخزن persistence

**File:** `architecture/domains/03-contracts/persistence/repository_port_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Persistence  
**Consumers:** Persistence adapters، domain repositories و Application.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف port عمومی و vendor-neutral برای load/save/query و در صورت مجاز بودن delete با optimistic concurrency، transaction outcome و integrity semantics.

## 2. Explicit exclusions
پیاده‌سازی SQL، schema migration، filesystem یا انتخاب database vendor.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Persistence.
- Allowed consumers: Persistence adapters، domain repositories و Application.
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
stable IDs، domain-owned aggregate contracts، operation result و transaction primitives.

## 5. Forbidden dependencies
وابستگی به ORM/database driver در domain contracts، query SQL خام در دامنه و shared-table ownership.

## 6. Inputs and outputs
ورودی: typed repository operation. خروجی: typed result، versioned entity یا persistence error.

## 7. Contract schema and invariants

CTR-022 defines the public persistence port. It does not define table layout, SQL, ORM model, database vendor or migration implementation.

Required operation semantics:
- `load(entity_id)`: returns a typed found/not-found result; storage unavailability, integrity failure and timeout are not converted to not-found.
- `save(entity, expected_version, idempotency_key)`: creates or updates atomically within the declared aggregate boundary. Updates require expected_version; mismatch returns CONFLICT and must not overwrite newer state.
- `query(query_spec, page_request)`: read-only, bounded criteria and page size; continuation cursor is opaque and bound to query/sort/schema version. No unbounded full-table scan is implied.
- `delete(entity_id, expected_version)`: available only for entity types whose lifecycle and retention policy explicitly permit deletion; no implicit hard delete.
- `transaction_scope`: exact set of writes that commit atomically; cross-aggregate atomicity is not implied unless adapter evidence proves it.
- `idempotency_key`: scoped to operation + entity/resource + retention window; not a global exactly-once guarantee.
- `expected_version`: optimistic concurrency token; monotonic within the declared aggregate scope.
- `cancellation/deadline`: cancellation outcome and commit state must be explicit; cancellation after commit cannot be reported as no effect.
- `result_ref`: CTR-024 OperationResult with explicit effect state.

The port exposes domain-owned typed entities and query specifications only. No SQL string, ORM session, database row, table name or driver exception crosses this boundary.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Not-found, conflict, unavailable, integrity failure, permission denial, timeout, cancellation and unknown commit outcome are distinct. If commit may have occurred but acknowledgement is lost, return UNKNOWN and require reconciliation; never retry blindly.

## 9. Security and privacy
data classification، encryption/retention policy reference، no secret storage by default.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
optimistic concurrency/version checks؛ transaction atomicity و cancellation semantics صریح.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41; §25 requires typed repository port, transactions, integrity and recovery.
- PH-01 G-LIFECYCLE, G-PRIVACY, G-PROVENANCE and G-TRACE.
- CAP-DATA-001 covers storage/data integrity where mapped; CAP-OPS-001 covers transaction/resource lifecycle; CAP-QUAL-001/CAP-VAL-001 cover contract and independent acceptance.
- CTR-022 owns the port semantics; Persistence owns schema, migration and adapter implementation.

## 13. Required tests

1. Contract tests for load/save/query and conditionally permitted delete across every adapter.
2. Prove save with expected_version mismatch returns CONFLICT and does not overwrite.
3. Inject failure before commit, during commit and after commit-before-ack; classify effect state correctly.
4. Verify atomicity within the declared transaction scope; no broader atomicity claim.
5. Test idempotency for same key/same payload and same key/different payload.
6. Verify bounded pagination, cursor integrity, query scope and maximum page size after approval.
7. Test cancellation/timeout before and after commit; unknown commit state requires reconciliation.
8. Test integrity/hash mismatch, unavailable storage, permission denial and recovery.
9. Verify no SQL/ORM/driver type leaks through public signatures or serialized results.
10. Run migration/adapter conformance against actual supported database versions.

## 14. Acceptance evidence
contract suite، transaction traces، schema/version metadata و DB adapter evidence.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare port and unit-of-work boundaries with SQLAlchemy repository/session practices and typed validation with Pydantic. This is not a ranking claim; acceptance requires transaction, concurrency, integrity and adapter-conformance evidence.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
