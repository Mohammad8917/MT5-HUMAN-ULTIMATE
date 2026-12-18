# CTR-005 — پاکت رویداد دامنه

**File:** `architecture/domains/03-contracts/events/domain_event_envelope.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Events  
**Consumers:** event producers/consumers، Application و Observability.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility

تعریف معنای transport-neutral رویداد دامنه به‌عنوان fact تغییرناپذیر پس از ثبت موفق transition، شامل هویت، causality، زمان وقوع و provenance.

## 2. Explicit exclusions

تعریف serialization/wire format، broker، delivery guarantee یا business-specific event payload schema؛ این موارد در CTR-006 و adapter/domain owner قرار دارند.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Events.
- Allowed consumers: event producers/consumers، Application و Observability..
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
stable identifiers، timestamp primitives، correlation/trace context و schema versioning.

## 5. Forbidden dependencies
وابستگی به broker، transport، domain internals، mutable payload یا event handler implementation.

## 6. Inputs and outputs
ورودی: domain fact پس از commit/state transition. خروجی: immutable DomainEvent envelope.

## 7. Contract schema and invariants

CTR-005 owns semantic meaning, not wire serialization. A DomainEvent represents a fact that has already occurred and is not a command or proposal.

Required semantic members:
- `event_id`: stable opaque event identifier; unique within the approved event identity scope.
- `event_type`: registered event type identifier, not a free-form display name.
- `schema_version`: version of the event payload schema, distinct from application/build version.
- `producer_domain`: registered producer domain identity.
- `aggregate_id` and `aggregate_version`: present when the event describes an aggregate transition; version is monotonic within that aggregate scope.
- `occurred_at`: timezone-aware UTC instant when the domain fact occurred. Capture/processing/persistence times are separate metadata and must not overwrite it.
- `correlation_id` and optional `causation_id`: causal linkage; neither is an authorization credential.
- `payload_ref` or registered typed payload: domain-owned data only, with no adapter handle or private class.
- `provenance_ref`: required when the event asserts an evidence-derived observation/result.
- `privacy_class`: registered classification used by consumers and exporters.

An event is emitted only after its represented state transition is committed. A rejected command is not represented as a successful domain fact. Event consumers must tolerate duplicate delivery; the envelope does not promise exactly-once delivery.

## 8. Errors and uncertainty
duplicate/out-of-order/unknown schema باید semantics روشن داشته باشد؛ event بدون source identity invalid است.
- Invalid, missing, stale or conflicting data returns typed contract failure or explicit UNKNOWN/ABSTAIN state.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
payload باید data-minimized و secret-free باشد؛ privacy classification و retention metadata لازم است.
- Validate untrusted payloads at trust boundaries; bound sizes/depths; redact secrets and personal data.
- No credentials, account identifiers or order execution fields unless explicitly required by an approved future scope (not current scope).

## 10. State ownership and concurrency
at-least-once compatible consumers؛ idempotency key؛ ordering فقط در scope اعلام‌شده تضمین شود.
- Contract values are immutable; mutable state remains with the owning domain.
- Consumers must tolerate duplicate delivery/retry only where explicitly specified.

## 11. Lifecycle and compatibility
- Every contract has a stable ID, schema version, owner, producer/consumer register and deprecation policy.
- Breaking changes require a new major schema version, migration plan and consumer impact review.
- Additive changes require compatibility tests for old/new producers and consumers.

## 12. Requirement and CAP traceability

- Engineering Constitution §38.2 requires schema version, correlation ID, UTC occurrence time and explicit retry/idempotency policy; it explicitly states an internal event bus does not itself guarantee delivery or exactly-once.
- PH-01 G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE as applicable.
- CAP-OPS-001 for actual subscription/resource lifecycle; CAP-QUAL-001 for reproducible contract tests; CAP-VAL-001 for independent acceptance.
- Domain-specific CAPs are linked only where the event directly carries evidence required by their assertions.

## 13. Required tests

1. Producer contract: reject missing/invalid event ID, event type, schema version, producer identity, UTC occurrence time and required aggregate identity.
2. Causality: validate correlation/causation references and reject self/cyclic causation where the event graph policy requires it.
3. Aggregate ordering: test monotonic aggregate version within the declared aggregate scope; do not infer global ordering.
4. Commit semantics: prove no success/fact event is emitted before the represented state transition commits.
5. Duplicate delivery: deliver the same event repeatedly and prove consumer idempotency is governed by event ID and consumer-owned deduplication scope.
6. Out-of-order delivery: verify explicit consumer behavior; never silently reorder without a declared sequence rule.
7. Privacy: verify payload/reference classification and secret/PII redaction.
8. Compatibility: test old/new payload schema versions and unknown versions under the approved registry policy.
9. No exactly-once assertion may be derived from an in-process event bus or mock transport.

## 14. Acceptance evidence
event fixture hashes، schema registry version، producer/consumer conformance results.
Evidence must identify exact schema version/hash, producer and consumer versions, commit, build, fixtures, test layer, expected/actual results, artifact hashes and verifier.

## 15. Release gates
- Contract must be independent of adapter implementation.
- Ownership and dependency direction must be unambiguous.
- No silent coercion, implicit authority or loss of provenance.
- All mandatory consumers pass compatibility tests before schema release.

## 16. Change control
- Changes require owner review, consumer impact analysis and scoped PR.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare only semantic event boundaries with domain-event patterns and OpenTelemetry causal context. CTR-005 is not a broker or wire-schema benchmark. This is a review rubric, not a ranking claim; acceptance requires the semantic assertions in §13 and independent evidence.

## 18. Open decisions

- Exact serialization format, encoding and canonical wire schema are owned by CTR-006 and remain OPEN pending ADR.
- Event type registry and aggregate-version policy require owner-approved registry rules.
- Adapter-specific delivery guarantee, ordering scope, retry limits, retention and dead-letter behavior remain OPEN until adapter conformance is designed.
- Numeric payload bounds require workload measurements; do not guess.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
