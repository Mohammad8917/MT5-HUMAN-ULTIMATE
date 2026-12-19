# CTR-021 — قرارداد مشاهده بصری

**File:** `architecture/domains/03-contracts/observation/visual_observation_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observation  
**Consumers:** Vision، Chart Engine، Market Data، Market Structure، Intelligence و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف یک observation ساختاریافته و evidence-bound از محتوای بصری، با region/coordinate frame، engine provenance، quality و uncertainty؛ بدون OCR/vision execution.

## 2. Explicit exclusions
گرفتن screenshot، اجرای OCR/vision یا استنتاج بازار.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observation.
- Allowed consumers: Vision، Chart Engine، Market Data، Market Structure، Intelligence و Validation.
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
EvidenceReference، ProvenanceReference، ChartSnapshot، stable IDs و time primitives.

## 5. Forbidden dependencies
وابستگی به engine-specific object، داده بازار خارجی، MT5 API/MQL5 bridge یا raw UI execution.

## 6. Inputs and outputs
ورودی: source evidence و observation payload. خروجی: VisualObservation typed و provenance-linked.

## 7. Contract schema and invariants

Required members:
- `observation_id`: stable typed identity.
- `evidence_ref`: CTR-009 reference to the exact source frame/artifact.
- `region`: bounding rectangle/polygon in an explicitly named coordinate space and version; bounds must be inside source dimensions.
- `observation_type` and `value`: registered typed observation; no arbitrary executable object.
- `observed_at`: timezone-aware UTC instant.
- `engine_id`, `engine_version` and `preprocessing_provenance_ref`: exact processing lineage.
- `quality_state`: VALID, LOW_QUALITY, OCCLUDED, OUT_OF_BOUNDS, CONFLICTING or UNKNOWN.
- `confidence_value` and `confidence_scale`: required together if a numeric confidence is emitted; scale/range and calibration status must be explicit.
- `uncertainty_reason_codes`: registered reasons for ambiguity or abstention.

Confidence is not a probability unless a calibration method, dataset, version and calibration evidence are supplied. OCR text is an observation, not guaranteed truth. Low-quality, occluded, conflicting or uncalibrated evidence cannot silently become a high-confidence fact. The contract does not own the engine or make market inferences.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Out-of-bounds region, missing source evidence, mismatched coordinate version, unsupported engine version or conflicting observations yields UNKNOWN/ABSTAIN or typed failure. Numeric confidence thresholds remain OPEN until calibrated corpus evidence and owner approval exist.

## 9. Security and privacy
raw frame access scoped؛ PII/credentials redacted؛ image size/format bounded.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
immutable observation؛ engine execution resources در Vision owner؛ concurrent batch output deterministic.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41.
- PH-01 G-FRESHNESS, G-PROVENANCE, G-PRIVACY and G-TRACE.
- CAP-VIS-001 and CAP-CHART-001 apply where the observation is a vision/chart observation; CAP-OPS-001 covers processing resource lifecycle.
- This contract defines the observation record only; Vision owns OCR/model execution and calibration evidence.

## 13. Required tests

1. Verify evidence reference, frame dimensions, coordinate-space identity/version and region containment.
2. Reject out-of-bounds/negative/empty regions and malformed polygons.
3. Verify engine/model and preprocessing version are recorded and linked through CTR-010.
4. Test quality states VALID/LOW_QUALITY/OCCLUDED/OUT_OF_BOUNDS/CONFLICTING/UNKNOWN.
5. Ensure uncalibrated confidence is never represented as a probability or used as a probability threshold.
6. For calibrated confidence, require calibration dataset/version, metric and independent calibration report.
7. Test conflicting OCR/vision observations and ensure UNKNOWN/ABSTAIN is preserved.
8. Test privacy redaction, payload bounds, deterministic serialization and schema compatibility.

## 14. Acceptance evidence
original evidence hash، engine/version، preprocessing manifest، region map و corpus/test report.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare typed observation models with Pydantic and evidence lineage with OpenTelemetry/provenance practice. This is not a ranking claim; acceptance requires calibrated confidence claims, region validity and traceable source evidence.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
