# CTR-009 — قرارداد ارجاع شواهد

**File:** `architecture/domains/03-contracts/evidence/evidence_reference_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Evidence  
**Consumers:** Observation، Vision، Intelligence، Drawing، Persistence، Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility

تعریف metadata reference تغییرناپذیر برای یک artifact شواهد ثبت‌شده؛ بدون ذخیره، تولید، تبدیل یا دسترسی مستقیم به artifact.

## 2. Explicit exclusions
ذخیره خود artifact، تولید screenshot یا مالکیت پردازش تصویر.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Evidence.
- Allowed consumers: Observation، Vision، Intelligence، Drawing، Persistence، Validation.
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
stable identifiers، timestamp، privacy classification و storage port contract.

## 5. Forbidden dependencies
مسیر فایل آزاد، URL دلخواه، reference بدون integrity hash یا دسترسی بدون authorization.

## 6. Inputs and outputs
ورودی: evidence artifact registration. خروجی: EvidenceReference قابل اعتبارسنجی.

## 7. Contract schema and invariants

EvidenceReference identifies one immutable evidence artifact. It is not the artifact bytes and is not an arbitrary filesystem path or URL.

Required fields:
- `evidence_id`: stable typed identifier.
- `artifact_locator_ref`: opaque reference resolved only by the approved storage port; never a raw path, URL or native handle.
- `content_digest`: digest plus explicit `hash_algorithm_id`; algorithm is registry-controlled and not inferred.
- `byte_size`: non-negative byte count, subject to approved maximum.
- `media_type`: registered media type, not an arbitrary executable/content hint.
- `source_identity_ref`: verified source/window/process/device identity where applicable.
- `captured_at`: timezone-aware UTC instant; distinguish from registered_at/processed_at.
- `schema_version`: version of this reference metadata.
- `privacy_class`, `access_scope`, `retention_policy_ref`: mandatory handling controls.
- `integrity_state`: REGISTERED_UNVERIFIED, VERIFIED, MISMATCH or UNAVAILABLE; a reference is not trusted until digest verification succeeds.

The artifact is immutable after registration. Any redaction, crop, transform or correction creates a new artifact/reference with a new digest and provenance link. Consumers must request access through the storage port and reverify integrity according to policy.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing artifact, inaccessible locator, digest mismatch, expired retention or unauthorized scope means the evidence is NOT PROVEN/unavailable. No consumer may fall back to a similarly named file or trust a stale cached artifact.

## 9. Security and privacy
data minimization، access control، encryption-at-rest policy reference، redaction و retention enforcement.
- Validate all untrusted inputs; bound payload sizes and nested structures; redact sensitive values.
- Apply least privilege, access scope and retention policy.

## 10. State ownership and concurrency
immutable reference; artifact write atomic; concurrent registration idempotent by content identity.
- Contract values are immutable; mutable state belongs to the domain owner.
- Concurrency and idempotency semantics must be explicit, not inferred.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require a major version, consumer impact review, migration and deprecation window.
- Cleanup, cancellation, delivery and replay guarantees are stated explicitly where relevant.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–28, 38–41; §25 requires hash, timestamp, dimensions, source identity and immutable evidence.
- PH-01 G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers storage/resource lifecycle; CAP-QUAL-001 covers integrity/contract test enforcement; CAP-VAL-001 covers independent evidence acceptance.
- CTR-009 owns artifact identity/integrity metadata; CTR-010 owns derivation lineage.

## 13. Required tests

1. Reject missing ID, locator ref, digest algorithm, digest, byte size, media type, source identity or privacy/access metadata.
2. Register an artifact and verify its digest against actual bytes; altered bytes must produce MISMATCH.
3. Prove a filesystem path, arbitrary URL or native handle cannot be supplied as artifact_locator_ref.
4. Verify captured_at is timezone-aware UTC and distinct from processing/registration time.
5. Test retention expiry, access denial, missing artifact and unavailable storage; all remain NOT PROVEN/unavailable.
6. Verify redaction/transformation creates a new evidence ID/digest and links to the source via CTR-010.
7. Test size/media-type bounds and malicious payload metadata; numeric limits remain OPEN until workload/security review.
8. Ensure logs and evidence manifests never contain secret/PII payloads.

## 14. Acceptance evidence
artifact hash, metadata, access audit, timestamp and verifier identity.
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

Compare artifact integrity and provenance discipline with immutable build/evidence artifact practices and OpenTelemetry trace references. This is not a ranking claim; acceptance requires digest verification, scoped access and retention evidence.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
