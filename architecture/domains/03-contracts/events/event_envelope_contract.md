# CTR-006 — قرارداد envelope پیام رویداد

**File:** `architecture/domains/03-contracts/events/event_envelope_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Events  
**Consumers:** event producers، consumers، application messaging و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility

تعریف schema canonical و قواعد validation/serialization برای wire representation رویداد دامنه؛ معنا و causality خود رویداد در CTR-005 مالکیت دارد.

## 2. Explicit exclusions

تعریف business-event semantics، broker/transport، delivery/retry scheduler یا business payload schema اختصاصی.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Events.
- Allowed consumers: event producers، consumers، application messaging و validation.
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
CTR-005، identifier/time/trace context primitives و event schema registry interface.

## 5. Forbidden dependencies
وابستگی به broker SDK، concrete handler یا domain internals.

## 6. Inputs and outputs
ورودی: event metadata و payload تایپ‌شده. خروجی: canonical envelope معتبر یا validation error.

## 7. Contract schema and invariants

CTR-006 defines the serialized envelope shape that implements the semantic event model in CTR-005. It must not create a second event model.

| Field | Contract type | Requiredness | Semantics |
|---|---|---|---|
| `event_id` | `StableIdentifier<DomainEvent>` | Required | Stable event identity; duplicate delivery preserves the same ID |
| `event_type` | Registered event-type ID | Required | Resolves to one registered payload schema |
| `schema_version` | Registered schema version | Required | Version of the event payload schema, not the application build |
| `producer_domain` | Registered domain ID | Required | Domain that owns the fact |
| `occurred_at` | Aware UTC instant | Required | Domain fact occurrence time |
| `aggregate_id` | Stable aggregate ID | Conditional | Required for aggregate-scoped state transitions |
| `aggregate_version` | Non-negative integer within aggregate scope | Conditional | Required with aggregate_id; monotonic within that aggregate |
| `correlation_id` | Stable correlation ID | Required | End-to-end causal grouping; not authorization |
| `causation_id` | Stable event/command ID | Optional | Direct causal predecessor |
| `payload` | Registered typed payload | Required | Must validate against event_type + schema_version |
| `privacy_class` | Registered classification | Required | Controls handling/export |
| `provenance_ref` | ProvenanceReference | Conditional | Required for evidence-derived claims |

**Field-level schema completeness finding — OPEN / BLOCKING**

The table above is currently a semantic field inventory, not an implementation-ready serialized schema. It does not yet provide, for every field, the mandatory canonical field ID, exact wire representation, nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, producer and authorized-consumer ownership, lifecycle/immutability details, or field-level compatibility and test obligations required by CTR-035 §5. The present type labels and requiredness descriptions must not be treated as substitutes for those attributes.

No field IDs, wire types, defaults, bounds, privacy classifications, ownership assignments or compatibility rules are inferred or invented here. Each missing attribute remains OPEN until supported by an approved source/ADR and reviewed by the contract owner. Consequently, this schema is NOT READY for implementation or acceptance.

The exact wire encoding, canonical field ordering/normalization, maximum payload size and registry backend remain OPEN pending an ADR and target/workload evidence. Until approved, no JSON/MessagePack/Protobuf format or numeric limit is implied. Unknown event type/schema version, duplicate canonical field names, malformed UTC timestamps and payload/schema mismatch are rejected; unknown values are never silently coerced.

## 8. Errors and uncertainty
missing ID/version، invalid timestamp، unknown producer و payload mismatch باید reject شوند.
- Invalid or unverifiable data is rejected or explicitly marked UNKNOWN/NOT PROVEN.
- Distinguish FAIL, BLOCKED, OPEN and NOT PROVEN.

## 9. Security and privacy
payload محدود و secret-free؛ privacy label اجباری برای داده حساس.
- Validate all untrusted inputs; bound payload sizes and nested structures; redact sensitive values.
- Apply least privilege, access scope and retention policy.

## 10. State ownership and concurrency
immutable serialization; delivery duplicates با idempotency key کنترل شوند.
- Contract values are immutable; mutable state belongs to the domain owner.
- Concurrency and idempotency semantics must be explicit, not inferred.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require a major version, consumer impact review, migration and deprecation window.
- Cleanup, cancellation, delivery and replay guarantees are stated explicitly where relevant.

## 12. Requirement and CAP traceability

- Engineering Constitution §38.2: versioned event schema, correlation ID, UTC occurrence time and explicit retry/idempotency semantics; no implicit exactly-once guarantee.
- PH-01 G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE as applicable.
- CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 support lifecycle, reproducible contract conformance and independent acceptance.
- CTR-005 owns event semantics; CTR-006 owns only the serialized envelope schema.

## 13. Required tests

1. Validate every required/conditional field and reject missing/null/type-mismatched values.
2. Verify event_type + schema_version resolves to exactly one registered payload schema.
3. Verify occurred_at is timezone-aware UTC; reject naive timestamps and invalid offsets.
4. Verify aggregate_id and aggregate_version appear together when required; reject negative or non-monotonic versions within a declared aggregate scope.
5. Verify correlation/causation references are syntactically valid and not treated as authorization.
6. Reject duplicate keys, malformed encoding, unknown required enum values and payload/schema mismatch.
7. Test canonical serialization determinism after the encoding/canonicalization ADR is approved.
8. Test duplicate delivery and confirm the same event_id is preserved; do not claim exactly-once transport.
9. Test old/new schema compatibility and explicitly rejected breaking versions.
10. Test payload-size/depth limits at limit and limit+1 after numeric limits are approved.

## 14. Acceptance evidence
schema hash، golden vectors، producer/consumer conformance artifacts.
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

Compare serialization discipline with Pydantic schema validation and OpenTelemetry event/trace conventions. The exact encoding and registry are deliberately not selected here. This is a review rubric, not a ranking claim; acceptance requires the field and compatibility assertions in §13.

## 18. Open decisions

- Canonical wire format, encoding, normalization and schema registry implementation require ADR.
- Payload byte/depth/field limits require target workload measurements and approval.
- Compatibility window, deprecation duration and old-version consumer support require an explicit policy.
- No transport delivery guarantee is implied by this schema.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
