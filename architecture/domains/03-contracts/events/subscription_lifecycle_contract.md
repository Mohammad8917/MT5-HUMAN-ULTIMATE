# CTR-008 — قرارداد چرخه عمر subscription

**File:** `architecture/domains/03-contracts/events/subscription_lifecycle_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Events  
**Consumers:** Application، event adapterها، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility

تعریف state machine و completion semantics برای subscribe/unsubscribe، delivery contract، cancellation و backpressure در event consumer.

## 2. Explicit exclusions
پیاده‌سازی broker یا مالکیت event business logic.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Events.
- Allowed consumers: Application، event adapterها، Observability و Validation.
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
event envelope، cancellation token، bounded-work و resource lifecycle contracts.

## 5. Forbidden dependencies
subscription بدون owner، implicit background task، unbounded queue، callback بعد از unsubscribe completion.

## 6. Inputs and outputs
ورودی: subscription request و consumer identity. خروجی: subscription handle و explicit lifecycle result.

## 7. Contract schema and invariants

CTR-008 defines a subscription handle lifecycle, not the broker or event business logic.

Required members:
- `subscription_id`, `consumer_id`, `event_filter_id`: stable registered identities.
- `delivery_mode`: adapter-declared guarantee; values and actual guarantees must be documented per adapter, never inferred.
- `buffer_policy`: bounded queue capacity, overflow behavior and backpressure policy; numeric capacity remains OPEN until workload approval.
- `state`: REQUESTED, ACTIVE, CANCELLING, DRAINING, CLOSED, FAILED or UNKNOWN.
- `cancellation_scope`, `deadline_utc`, `created_at`: cancellation identity and UTC timestamps; elapsed waits use monotonic clock.
- `in_flight_count` and `acknowledgement_ref`: required for unsubscribe completion.
- `failure_ref`: optional CTR-004/CTR-031 reference.

Unsubscribe semantics:
- Unsubscribe is idempotent.
- Once unsubscribe is acknowledged COMPLETE, no new callback may begin for that subscription.
- Already in-flight callbacks must either finish within the approved deadline or be explicitly cancelled and reported.
- CLOSED requires zero in-flight callbacks, queue/resource release and verified cleanup.
- If the deadline expires or callback/cleanup state is unknown, result is TIMED_OUT/UNKNOWN, never CLOSED.
- Delivery is not exactly-once by default; duplicate/loss/order behavior is declared by each adapter.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown delivery guarantee, unbounded queue, lost acknowledgement, callback after CLOSED or unresolved in-flight work => FAILED/UNKNOWN and release remains blocked. An unsubscribe request is not proof of completion.

## 9. Security and privacy
authorization و data filtering قبل از delivery؛ event payload privacy scope حفظ شود.
- Validate all untrusted inputs; bound payload sizes and nested structures; redact sensitive values.
- Apply least privilege, access scope and retention policy.

## 10. State ownership and concurrency
unsubscribe باید idempotent باشد؛ after-completion delivery ممنوع؛ bounded queue و backpressure مشخص؛ no leaked task.
- Contract values are immutable; mutable state belongs to the domain owner.
- Concurrency and idempotency semantics must be explicit, not inferred.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require a major version, consumer impact review, migration and deprecation window.
- Cleanup, cancellation, delivery and replay guarantees are stated explicitly where relevant.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–28, 38–41; §26 requires bounded queues/backpressure/cancellation and §38.2 rejects implicit exactly-once assumptions.
- PH-01 G-LIFECYCLE, G-PRIVACY and G-TRACE.
- CAP-OPS-001 directly covers subscription lifecycle, cancellation, backpressure and shutdown.
- CTR-008 owns subscription lifecycle; CTR-025 owns bounded work; CTR-032 owns resource leases; CTR-034 owns coordinated shutdown.

## 13. Required tests

1. Test every subscription state transition and reject illegal transitions.
2. Prove unsubscribe is idempotent for repeated identical requests.
3. Race unsubscribe with new delivery and in-flight callbacks; after COMPLETE no callback may begin.
4. Verify in-flight callbacks finish or are cancelled within approved deadline; numeric deadline remains OPEN until workload approval.
5. Inject lost acknowledgement and cleanup failure; state must be UNKNOWN/FAILED, never CLOSED.
6. Saturate queue and verify bounded memory, explicit backpressure/overflow and loss accounting.
7. Verify adapter declares actual delivery/order/duplicate guarantees and never claims exactly-once without proof.
8. Verify cancellation/shutdown closes all subscriptions and no task/handle leaks remain.

## 14. Acceptance evidence
lifecycle traces، queue metrics، leak checks و adapter conformance results.
Evidence must identify exact schema version/hash, producer and consumer versions, commit, build, fixtures, test layer, expected/actual result, artifact hash and verifier.

## 15. Release gates
- No silent loss of events, provenance, ownership or lifecycle guarantees.
- Contract remains adapter-agnostic and independent of private implementation.
- All mandatory consumers pass compatibility tests.

## 16. Change control
- Changes require owner review, consumer impact analysis and scoped PR.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare lifecycle guarantees with OpenTelemetry listener/subscription patterns and structured concurrency. This is not a ranking claim; acceptance requires race, backpressure, unsubscribe and leak tests.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
