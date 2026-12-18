# CTR-007 — سیاست نسخه‌بندی رویداد

**File:** `architecture/domains/03-contracts/events/event_versioning_policy.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Events  
**Consumers:** تمام event producers/consumers و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility

تعریف قواعد compatibility، version evolution، deprecation، migration و consumer support برای schema رویداد؛ نه تعریف event payload یا transport.

## 2. Explicit exclusions
تغییر payload بدون version bump یا تضمین سازگاری بدون test.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Events.
- Allowed consumers: تمام event producers/consumers و validation.
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
event registry، ADR و contract test framework.

## 5. Forbidden dependencies
silent breaking change، version reuse، implicit migration یا حذف فیلد بدون consumer impact.

## 6. Inputs and outputs
ورودی: proposed schema change. خروجی: version decision، compatibility classification و migration obligations.

## 7. Contract schema and invariants

Versioning applies to the event payload schema referenced by CTR-006. The version is independent of application/build version.

**Compatibility classification**
- BREAKING: removes/renames a required field, changes type/units/meaning, tightens constraints incompatibly, changes enum meaning, or changes ordering/idempotency semantics. Requires a new major schema version and migration/consumer impact review.
- ADDITIVE: adds an optional field with explicit default/unknown-field policy or a new independently registered event type. May use a minor schema version only after old consumers are proven safe.
- NON_SEMANTIC: documentation/metadata change with no wire or behavior change; may use patch/document revision only and must not alter payload interpretation.

Exact version syntax and registry storage are OPEN pending ADR; the minimum rule is that breaking changes increment major and schema versions are never reused.

Every registered event version must define producer compatibility, consumer compatibility, migration function/version, deprecation start/end, replay policy and rollback/forward-compatibility constraints. Unknown major versions are rejected. Unknown additive fields may be ignored only when explicitly declared ignorable; unknown enum values must not silently map to a permissive default.

## 8. Errors and uncertainty

Missing consumer compatibility proof, undocumented migration, reused version, expired deprecation window or unsupported major version => BLOCKED/REJECTED. Replay is not a migration mechanism unless a versioned deterministic upcaster is approved.

## 9. Security and privacy
- Validate all untrusted inputs; bound payload sizes and nested structures; redact sensitive values.
- Apply least privilege, access scope and retention policy.

## 10. State ownership and concurrency
- Contract values are immutable; mutable state belongs to the domain owner.
- Concurrency and idempotency semantics must be explicit, not inferred.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- The consumer compatibility matrix is immutable per release; approved migrations must be pure and deterministic.
- Breaking changes require a major version, consumer impact review, migration and deprecation window.
- Cleanup, cancellation, delivery and replay guarantees are stated explicitly where relevant.

## 12. Requirement and CAP traceability

- Related normative references: Engineering Constitution §§12, 20, 28, 38–40; CAP-QUAL-001; PH-01 G-TRACE.
- Engineering Constitution §38.2 requires event schema version, correlation ID, UTC time and retry/idempotency policy; breaking contract changes require major version, migration/compatibility plan and deprecation window.
- PH-01 G-PROVENANCE, G-LIFECYCLE and G-TRACE.
- CAP-QUAL-001 covers reproducible schema/CI checks; CAP-VAL-001 covers independent acceptance.
- CTR-005 owns event semantics; CTR-006 owns serialized schema; CTR-007 owns evolution policy.

## 13. Required tests

1. Classify each proposed change as BREAKING, ADDITIVE or NON_SEMANTIC using the rules in §7.
2. Reject a breaking change without major version increment, migration and consumer impact record.
3. Prove additive changes remain readable by every supported old consumer before approval.
4. Verify old/new producer-consumer compatibility across the declared support window.
5. Reject schema version reuse and unknown major versions.
6. Test unknown fields and enum values under explicit forward-compatibility rules.
7. Test upcaster determinism, idempotency and provenance if migration/replay is supported.
8. Verify deprecation start/end, consumer inventory and removal gate.
9. Bind compatibility results to exact schema versions and commit SHAs.

## 14. Acceptance evidence
مقایسه با API evolution در FastAPI/Pydantic؛ قبولی: هیچ breaking event change بدون migration و consumer proof.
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

Compare schema evolution with versioned API/RFC practices in Pydantic/FastAPI ecosystems. This is not a ranking claim; acceptance requires old/new consumer proof, migration and no silent breaking change.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
