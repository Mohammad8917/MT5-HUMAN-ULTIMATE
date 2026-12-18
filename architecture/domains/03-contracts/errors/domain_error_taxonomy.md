# CTR-004 — طبقه‌بندی خطاهای دامنه

**File:** `architecture/domains/03-contracts/errors/domain_error_taxonomy.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Errors  
**Consumers:** تمام دامنه‌ها، Application، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility
تعریف taxonomy پایدار برای validation, conflict, unavailable, stale, unauthorized, timeout, cancellation, integrity و unexpected failure.

## 2. Non-responsibilities
ساخت exceptionهای اختصاصی در همه دامنه‌ها یا تصمیم‌گیری retry در caller.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Errors.
- Allowed consumers: تمام دامنه‌ها، Application، Observability و Validation..
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
stable identifiers، result status و observability context primitives.

## 5. Forbidden dependencies
وابستگی به logger implementation، UI presentation یا adapter-specific exception classes در public contract.

## 6. Inputs and outputs
ورودی: failure condition. خروجی: typed DomainError با stable code، category، safe context و retryability hint.

## 7. Contract schema and invariants
error_code، category، severity، operation_id، correlation_id، safe_message، cause reference، retryability، affected resource و partial outcome.
- Required/optional fields, units, coordinate/time semantics, nullability and enum evolution must be explicit in the eventual schema.
- Unknown fields and unknown enum values follow a documented forward-compatibility policy; they must never be silently interpreted as a permissive default.
- No contract grants execution authority.

## 8. Errors and uncertainty
error code پایدار؛ UNKNOWN outcome متمایز؛ retryability فقط hint و هرگز مجوز retry نامحدود نیست.
- Invalid, missing, stale or conflicting data returns typed contract failure or explicit UNKNOWN/ABSTAIN state.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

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
§§6, 8, 10, 26–27, 30, 40؛ G-LIFECYCLE/G-PRIVACY/G-TRACE

## 13. Required tests
taxonomy completeness، serialization، stable code compatibility، redaction، cancellation/timeout distinction و partial failure tests.
Include producer/consumer contract tests, serialization round-trip, malformed payloads, boundary values, compatibility matrix, fuzz/property tests where applicable and negative authorization tests.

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
مقایسه با error contracts در FastAPI و structured telemetry در OpenTelemetry؛ قبولی: errors typed، stable، redacted و قابل ردیابی.
Compare schema quality and validation discipline with Pydantic/FastAPI and lifecycle/observability practices with relevant reference projects. This is not a ranking claim; pass requires deterministic schema, compatibility and independently reproducible tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
