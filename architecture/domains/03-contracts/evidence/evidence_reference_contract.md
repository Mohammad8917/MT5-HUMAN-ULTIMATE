# CTR-009 — قرارداد ارجاع شواهد

**File:** `architecture/domains/03-contracts/evidence/evidence_reference_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Evidence  
**Consumers:** Observation، Vision، Intelligence، Drawing، Persistence، Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Contract stability:** Versioned public contract; schema compatibility is mandatory.

## 1. Single responsibility
تعریف reference امن و immutable به artifact شواهد با hash، media type، origin، time، scope و retention metadata.

## 2. Explicit exclusions
ذخیره خود artifact، تولید screenshot یا مالکیت پردازش تصویر.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Evidence.
- Allowed consumers: Observation، Vision، Intelligence، Drawing، Persistence، Validation..
- Consumers use only this contract; no consumer may depend on owner internals.

## 4. Allowed dependencies
stable identifiers، timestamp، privacy classification و storage port contract.

## 5. Forbidden dependencies
مسیر فایل آزاد، URL دلخواه، reference بدون integrity hash یا دسترسی بدون authorization.

## 6. Inputs and outputs
ورودی: evidence artifact registration. خروجی: EvidenceReference قابل اعتبارسنجی.

## 7. Contract schema and invariants
evidence_id، content hash، media type، byte size، origin/source identity، captured_at، schema version، retention class و access scope.
- Field names, types, units, nullability, bounds and enum evolution must be explicit.
- No implicit authority or permissive fallback is conveyed by a schema.

## 8. Errors and uncertainty
missing/corrupt artifact، hash mismatch، expired retention و inaccessible source => NOT PROVEN/typed error.
- Invalid or unverifiable data is rejected or explicitly marked UNKNOWN/NOT PROVEN.
- Distinguish FAIL, BLOCKED, OPEN and NOT PROVEN.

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
- Engineering Constitution §§8, 10, 12, 16, 25–28, 38–41 as applicable.
- Cross-cutting gates: G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE.
- Primary CAP links: CAP-QUAL-001, CAP-OPS-001 and domain-specific CAPs identified above.

## 13. Required tests
hash mismatch، stale reference، unauthorized access، media type/size bounds، retention expiry و round-trip tests.
Include producer/consumer contract tests, serialization, boundary/fuzz/property tests, compatibility tests, concurrency and negative-path tests as applicable.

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
مقایسه با evidence provenance و artifact integrity patterns؛ قبولی: every claim points to immutable verifiable evidence.
Compare contract rigor with Pydantic/FastAPI and lifecycle/telemetry patterns with OpenTelemetry; this is not a ranking claim. Pass requires deterministic schemas and independently reproducible tests.

## 18. Open decisions
- Approve serialization format, registry implementation, compatibility window and retention values where not fixed by normative sources.
- Numeric limits must come from workload/target measurements, not guesses.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
