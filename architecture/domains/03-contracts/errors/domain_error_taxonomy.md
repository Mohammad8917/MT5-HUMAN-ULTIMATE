# CTR-004 — طبقه‌بندی خطاهای دامنه

**File:** `architecture/domains/03-contracts/errors/domain_error_taxonomy.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Errors  
**Consumers:** تمام دامنه‌ها، Application، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility

تعریف envelope مشترک و پایدار برای طبقه‌بندی خطاهای validation، conflict، unavailable، stale، unauthorized، timeout، cancellation، integrity و unexpected failure.

## 2. Non-responsibilities
ساخت exceptionهای اختصاصی در همه دامنه‌ها یا تصمیم‌گیری retry در caller.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Errors.
- Allowed consumers: تمام دامنه‌ها، Application، Observability و Validation.
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
stable identifiers، result status و observability context primitives.

## 5. Forbidden dependencies
وابستگی به logger implementation، UI presentation یا adapter-specific exception classes در public contract.

## 6. Inputs and outputs
ورودی: failure condition. خروجی: typed DomainError با stable code، category، safe context و retryability hint.

## 7. Contract schema and invariants

The public DomainError is an immutable classification record. It describes a failure; it is not an operation result, recovery report or acceptance verdict.

Required fields:
- `error_id`: stable identifier for this occurrence.
- `error_code`: stable registered code; consumers branch on code, never on message text.
- `category`: one of VALIDATION, CONFLICT, UNAVAILABLE, STALE, UNAUTHORIZED, TIMEOUT, CANCELLED, INTEGRITY or UNEXPECTED.
- `severity`: one of INFO, WARNING, ERROR or CRITICAL; severity does not replace category.
- `operation_id` and optional `resource_id`: stable references to the affected operation/resource.
- `correlation_id`: causal diagnostic linkage only.
- `safe_message`: bounded, redacted human-readable summary; not a machine protocol.
- `cause_ref`: optional safe reference/category for the underlying cause; never serialize raw exception repr/traceback by default.
- `retry_disposition`: NEVER, CONDITIONAL or NOT_APPLICABLE. CONDITIONAL is a hint only; caller policy must define bounded attempts, deadline and idempotency.
- `effect_state`: NONE, PARTIAL or UNKNOWN when the error is associated with an operation that may have side effects.
- `occurred_at`: timezone-aware UTC instant.
- `field_path`/safe context: optional, bounded and redacted.

Cancellation is represented distinctly from an ordinary failure. An unknown side-effect state must never be downgraded to a normal retryable failure.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Malformed/missing code, unknown required category, invalid timestamp or unsafe context is rejected at the boundary. Unknown causes remain UNKNOWN. A retry disposition never authorizes an automatic or unbounded retry; the operation owner must validate idempotency, freshness, deadline and current state.

## 9. Security and privacy
redact secrets/PII، safe cause serialization، log injection resistance.
- Validate untrusted payloads at trust boundaries; bound sizes/depths; redact secrets and personal data.
- No credentials, account identifiers or order execution fields unless explicitly required by an approved future scope (not current scope).

## 10. State ownership and concurrency
immutable error value؛ concurrent aggregation deterministic؛ cancellation جدا از failure.
- Contract values are immutable; mutable state remains with the owning domain.
- Consumers must tolerate duplicate delivery/retry only where explicitly specified.

## 11. Lifecycle and compatibility
- Every contract has a stable ID, schema version, owner, producer/consumer register and deprecation policy.
- Breaking changes require a new major schema version, migration plan and consumer impact review.
- Additive changes require compatibility tests for old/new producers and consumers.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 25–27, 38–41 as applicable.
- PH-01 G-LIFECYCLE, G-PRIVACY and G-TRACE.
- CAP-OPS-001 covers propagation of timeout/cancellation and resource recovery; CAP-QUAL-001 covers schema/contract test enforcement; CAP-VAL-001 covers independent acceptance.
- CTR-004 owns failure classification only. CTR-024 owns operation outcome; CTR-031 owns operational failure reporting; CTR-023 owns acceptance verdict.

## 13. Required tests

1. Validate the complete category/severity/retry-disposition enums; reject unknown required values.
2. Assert error_code uniqueness and registry resolution; changing a message must not change the code.
3. Prove cancellation and timeout are distinguishable from validation failure.
4. Prove retry disposition is only a hint and cannot trigger a retry by itself.
5. Test effect_state NONE/PARTIAL/UNKNOWN propagation and ensure UNKNOWN is never represented as safe-to-retry.
6. Inject secret, PII, credential, private path and raw exception canaries; prove none cross the public diagnostic boundary.
7. Test deterministic serialization, malformed payloads, size/depth limits and version compatibility.
8. Verify error aggregation and logging preserve correlation without exposing sensitive data.

## 14. Acceptance evidence
error schema version، mapping table، test report و sample sanitized records.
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

Compare typed error classification with Pydantic/FastAPI validation errors and OpenTelemetry error conventions. This is a review rubric, not a ranking claim; acceptance requires stable codes, explicit side-effect uncertainty and independently reproducible tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
