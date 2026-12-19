# CTR-014 — پاکت پرس‌وجو

**File:** `architecture/domains/03-contracts/messages/query_envelope.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Messages  
**Consumers:** Application، query handlers، reporting و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف query envelope فقط‌خواندنی با query identity، scope، freshness requirement و cancellation/deadline semantics.

## 2. Explicit exclusions
تغییر state، command execution یا bypass کردن access policy.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Messages.
- Allowed consumers: Application، query handlers، reporting و Validation.
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable identifiers، trace context، evidence reference و result contract.

## 5. Forbidden dependencies and behaviors
side effect، implicit mutation، unbounded query، cross-domain internal access و query result بدون freshness metadata.

## 6. Inputs and outputs
ورودی: typed query. خروجی: immutable query envelope و result reference.

## 7. Contract schema and invariants

CTR-014 is a read-only request envelope. It cannot express a state-changing command, UI action or implicit authorization.

Required members:
- `query_id`: stable query identity.
- `query_type` and `schema_version`: registered query type and payload schema.
- `requester_ref` and `scope_ref`: authenticated requester reference and explicit data scope.
- `issued_at`: timezone-aware UTC instant.
- `deadline_utc`: optional absolute UTC deadline; elapsed runtime timeout uses a monotonic clock.
- `freshness_policy_ref`: explicit maximum-age/source-generation policy; no implicit “latest” guarantee.
- `consistency_requirement`: declared snapshot/read consistency level; unsupported levels are rejected.
- `page_request`: optional bounded page size and opaque continuation cursor bound to query type, filters, sort and schema version.
- `correlation_id`: causal diagnostic linkage only.
- `cancellation_scope`: optional cancellation identity.
- `result_ref`: typed result reference; the actual domain result schema remains owned by the producing domain.

A query must be side-effect free. It cannot create, modify or delete state, initiate MT5 input, or bypass a safety gate. Empty result, stale result, unavailable source, timeout and query failure are distinct outcomes. Pagination is bounded; cursor reuse with different filters/scope is rejected.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Invalid scope, unauthorized requester, expired deadline, stale source, unsupported consistency, malformed cursor or unknown query schema yields a typed rejection/UNKNOWN result. An empty result is not a failure; stale or unavailable data is never represented as fresh. A query envelope cannot authorize a command or visual action.

## 9. Security and privacy
least-privilege read scope، data minimization و redacted filters.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, attributes and execution scope.

## 10. State ownership and concurrency
query cancellable؛ bounded execution/pagination؛ consistent snapshot semantics.
- Contract values are immutable; mutable state belongs to the domain owner.
- Idempotency, ordering, cancellation and deadline semantics must be explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact analysis, migration and deprecation window.
- Replay and retry behavior must be explicitly specified; no unbounded retry.

## 12. Requirement and CAP traceability

- Engineering Constitution §§2, 8, 10, 16, 24–27, 35, 38–41 as applicable.
- PH-01 G-IDENTITY, G-FRESHNESS, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers bounded query lifecycle, cancellation and timeout; CAP-QUAL-001 covers schema/architecture tests; CAP-VAL-001 covers independent acceptance.
- CTR-014 owns query request metadata only; domain owners own query semantics and result payloads. CTR-013/012 are separate state-changing/visual-action boundaries.

## 13. Required tests

1. Verify every query type is registered and payload validates against the exact schema version.
2. Prove query handlers are read-only: no state mutation, file write, UI input or order/action side effect.
3. Test requester/scope authorization and cross-scope data denial.
4. Test deadline expiry before and during query; cancellation must propagate and release resources.
5. Test freshness expiry, stale source generation and conflicting snapshots; stale data cannot be labeled fresh.
6. Test empty result separately from failure, unavailable source, timeout and UNKNOWN.
7. Test page size at approved maximum and maximum+1; numeric limit remains OPEN until workload approval.
8. Test cursor binding to query type, filters, scope, sort and schema version; reject cursor reuse with changed query.
9. Test consistency requirement support and reject unsupported levels.
10. Verify UTC timestamps, monotonic timeout measurement, serialization and compatibility.

## 14. Acceptance evidence
query schema, execution trace, snapshot identity و integration test evidence.
Evidence must bind to exact contract version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual results and verifier.

## 15. Release gates
- No forbidden action or implicit authority can be expressed or accepted.
- Contracts remain adapter-agnostic and independent of private implementations.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare typed read-only request semantics with Pydantic/FastAPI and read consistency/pagination boundaries with SQLAlchemy. This is not a ranking claim; acceptance requires side-effect-free, bounded, freshness-explicit and independently reproducible query contracts.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
