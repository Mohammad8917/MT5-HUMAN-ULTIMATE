# CTR-010 — قرارداد ارجاع provenance

**File:** `architecture/domains/03-contracts/evidence/provenance_reference_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Evidence  
**Consumers:** Vision، Market Data، Market Structure، Intelligence، Persistence و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility

تعریف DAG تغییرناپذیر lineage از source evidence تا transformation و output؛ بدون اجرای transformation یا نگهداری artifact.

## 2. Explicit exclusions
اجرای OCR/vision/analysis یا ذخیره خود evidence.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Evidence.
- Allowed consumers: Vision، Market Data، Market Structure، Intelligence، Persistence و Validation.
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
EvidenceReference، stable identifiers، tool/model version و timestamp primitives.

## 5. Forbidden dependencies
نتیجه مشتق‌شده بدون lineage، transformation بدون version یا provenance mutable.

## 6. Inputs and outputs
ورودی: source evidence و transformation records. خروجی: ProvenanceReference graph/reference.

## 7. Contract schema and invariants

ProvenanceReference records how one output was derived. It is distinct from CTR-009, which identifies the underlying artifact.

Required node fields:
- `provenance_id`: stable typed node identity.
- `output_evidence_ref`: CTR-009 reference to the derived output.
- `parent_evidence_refs`: ordered, non-empty source references where derivation requires inputs.
- `transform_id` and `transform_version`: registered transformation identity/version.
- `engine_or_model_id` and `engine_or_model_version`: exact processing implementation identity.
- `parameters_digest`: digest of canonical, redacted parameters; secret values are never embedded.
- `started_at` and `completed_at`: timezone-aware UTC instants.
- `environment_ref`: relevant platform/runtime/toolchain identity.
- `determinism_class`: DETERMINISTIC, SEEDED or NON_DETERMINISTIC.
- `replayability`: REPLAYABLE, PARTIALLY_REPLAYABLE or NOT_REPLAYABLE with reason.
- `output_digest`: digest algorithm ID and output digest.
- `confidence_metadata`: explicit scale/calibration semantics where a confidence value exists.

Lineage is an immutable directed acyclic graph. Parent ordering is meaningful when the transformation is order-sensitive. Cycles, missing parents, unsupported transform versions and digest mismatch invalidate the lineage. A claim is not reproducible merely because a provenance record exists.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing parent, cycle, transform mismatch, missing parameter digest, unsupported engine, unknown determinism or output hash mismatch => NOT PROVEN. If replay is not deterministic, preserve that limitation; never claim bit-for-bit reproducibility.

## 9. Security and privacy
parameters/config secrets redact؛ provenance access scoped و retention-linked.
- Validate all untrusted inputs; bound payload sizes and nested structures; redact sensitive values.
- Apply least privilege, access scope and retention policy.

## 10. State ownership and concurrency
lineage immutable DAG؛ concurrent writers use append-only records and deterministic IDs.
- Contract values are immutable; mutable state belongs to the domain owner.
- Concurrency and idempotency semantics must be explicit, not inferred.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require a major version, consumer impact review, migration and deprecation window.
- Cleanup, cancellation, delivery and replay guarantees are stated explicitly where relevant.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–28, 38–41; evidence lineage and reproducibility are mandatory for evidence-derived claims.
- PH-01 G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-QUAL-001 covers reproducible contract/test evidence; CAP-VAL-001 covers independent verification.
- CTR-009 owns artifact identity/integrity; CTR-010 owns transformation lineage and replayability metadata.

## 13. Required tests

1. Reject missing parent references, missing output reference or unresolved transform/engine version.
2. Detect direct and indirect cycles; the accepted lineage graph must be acyclic.
3. Verify every parent/output digest against CTR-009 metadata and available artifact bytes.
4. Verify parameter digest is canonical and contains no secret material.
5. Test parent ordering for order-sensitive transformations.
6. Replay deterministic transforms and compare output digest; seeded/non-deterministic transforms must preserve their declared replayability limits.
7. Test missing parent, corrupt parent, unsupported engine, partial lineage and output mismatch; all must remain NOT PROVEN.
8. Verify UTC start/completion timestamps and reject completion before start.

## 14. Acceptance evidence
provenance graph export، source hashes، transformation manifests و independent replay result.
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

Compare lineage with reproducible data-pipeline and OpenTelemetry trace-causality practices. This is not a ranking claim; acceptance requires acyclic, digest-linked lineage and honest replayability claims.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
