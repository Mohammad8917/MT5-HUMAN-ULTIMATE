# CTR-011 — قرارداد شناسه پایدار

**File:** `architecture/domains/03-contracts/identifiers/stable_identifier_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Identifiers  
**Consumers:** تمام دامنه‌ها و persistence/observability.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف primitive قرارداد شناسه opaque، typed و versionable با uniqueness scope و parsing/canonicalization rules؛ بدون انتخاب الگوریتم تولید.

## 2. Explicit exclusions
تولید شناسه‌های وابسته به business meaning یا افشای شناسه‌های حساب/سیستم‌عامل.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Identifiers.
- Allowed consumers: تمام دامنه‌ها و persistence/observability.
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
primitive type definitions و cryptographic/random source port در implementation layer.

## 5. Forbidden dependencies and behaviors
شناسه مشتق از نام/قیمت/اطلاعات شخصی، counter process-local به‌عنوان globally unique یا UUID parsing permissive.

## 6. Inputs and outputs
ورودی: identifier request یا serialized ID. خروجی: typed ID معتبر و immutable.

## 7. Contract schema and invariants

Required members/semantics:
- `identifier_type`: registered namespace/type discriminator; IDs from different types are not interchangeable.
- `identifier_value`: opaque encoded value; consumers must not parse business meaning from it.
- `format_version`: identifier format version, distinct from the owning entity schema version.
- `uniqueness_scope`: explicit scope (for example entity type, tenant-free application scope or operation scope); no global uniqueness is claimed unless explicitly proven.
- `canonical_form`: exact case/encoding/normalization and comparison semantics.
- `created_at`: optional timezone-aware UTC creation instant when the owning contract needs it; time is not part of identity unless explicitly declared.

Invariants:
- IDs must not contain credentials, secrets, account numbers or personal data.
- IDs must not be derived from mutable business fields or display labels.
- A process-local counter is not globally unique.
- Parsing is strict; malformed, wrong-type or non-canonical IDs are rejected.
- Collision behavior must fail safely; no silent reassignment or aliasing.
- The concrete generator/algorithm, entropy requirements and collision probability target remain OPEN pending a security-reviewed ADR and platform evidence.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown namespace/version, invalid encoding, wrong type, normalization collision or out-of-scope ID => typed rejection. IDs are identifiers only and never grant authorization or access.

## 9. Security and privacy
تولید thread-safe و collision policy explicit؛ monotonicity فقط اگر requirement دارد.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, attributes and execution scope.

## 10. State ownership and concurrency
§§10, 16, 25, 26, 40؛ CAP-QUAL-001/CAP-DATA-001؛ G-TRACE
- Contract values are immutable; mutable state belongs to the domain owner.
- Idempotency, ordering, cancellation and deadline semantics must be explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact analysis, migration and deprecation window.
- Replay and retry behavior must be explicitly specified; no unbounded retry.

## 12. Requirement and CAP traceability

- Engineering Constitution §§2, 8, 10, 16, 24–27, 35, 38–41.
- PH-01 G-IDENTITY, G-PRIVACY and G-TRACE.
- CAP-QUAL-001 supports deterministic schema/architecture checks; CAP-VAL-001 supports independent acceptance.
- CAP-DATA-001 applies only to data identity/storage assertions where directly mapped; no universal uniqueness claim is made.

## 13. Required tests

1. Test strict parse/serialize round-trip for every registered identifier type/version.
2. Reject malformed, wrong-type, non-canonical, case/Unicode-normalization collision and unknown-version values.
3. Test concurrent generation and collision handling on each supported platform/runtime.
4. Verify no identifier contains or derives from PII, credentials, account identifiers or mutable display labels.
5. Prove uniqueness only within the declared scope; test collisions and scope boundaries.
6. Verify IDs are not treated as authorization credentials.
7. Test compatibility/migration for any format-version change and preserve old ID resolvability where required.

## 14. Acceptance evidence
مقایسه با identifier models در SQLAlchemy/Pydantic؛ قبولی: typed, opaque, stable و scope روشن.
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

Compare typed identity boundaries with Pydantic and SQLAlchemy identity-map practices. This is not a ranking claim; acceptance requires explicit scope, strict parsing and measured collision safety.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
