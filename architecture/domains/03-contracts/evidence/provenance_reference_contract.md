# CTR-010 — قرارداد ارجاع provenance

**File:** `architecture/domains/03-contracts/evidence/provenance_reference_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Evidence  
**Consumers:** Vision، Market Data، Market Structure، Intelligence، Persistence و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility
ثبت lineage بین منبع مشاهده، تبدیل‌ها، engine/version، پارامترها و نتیجه مشتق‌شده برای بازتولید ادعا.

## 2. Explicit exclusions
اجرای OCR/vision/analysis یا ذخیره خود evidence.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Evidence.
- Allowed consumers: Vision، Market Data، Market Structure، Intelligence، Persistence و Validation..
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
EvidenceReference، stable identifiers، tool/model version و timestamp primitives.

## 5. Forbidden dependencies
نتیجه مشتق‌شده بدون lineage، transformation بدون version یا provenance mutable.

## 6. Inputs and outputs
ورودی: source evidence و transformation records. خروجی: ProvenanceReference graph/reference.

## 7. Contract schema and invariants
source IDs، parent refs، transform ID/version، engine/model version، parameters hash، timestamp، output hash و confidence semantics.
- Field names, types, units, nullability, bounds and enum evolution must be explicit.
- No implicit authority or permissive fallback is conveyed by a schema.

## 8. Errors and uncertainty
missing parent، cyclic lineage، hash mismatch، unsupported engine version و incomplete transform => NOT PROVEN.
- Invalid or unverifiable data is rejected or explicitly marked UNKNOWN/NOT PROVEN.
- Distinguish FAIL, BLOCKED, OPEN and NOT PROVEN.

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
- Engineering Constitution §§8, 10, 12, 16, 25–28, 38–41 as applicable.
- Cross-cutting gates: G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- Primary CAP links: CAP-QUAL-001, CAP-OPS-001 and domain-specific CAPs identified above.

## 13. Required tests
DAG cycle detection، parent existence، transform reproducibility، version mismatch، hash verification و partial lineage tests.
Include producer/consumer contract tests, serialization, boundary/fuzz/property tests, compatibility tests, concurrency and negative-path tests as applicable.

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
مقایسه با OpenTelemetry trace lineage و reproducible data pipelines؛ قبولی: هر مشتق قابل ردیابی و بازبینی مستقل باشد.
Compare contract rigor with Pydantic/FastAPI and lifecycle/telemetry patterns with OpenTelemetry; this is not a ranking claim. Pass requires deterministic schemas and independently reproducible tests.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
