# CTR-002 — قرارداد snapshot چارت

**File:** `architecture/domains/03-contracts/chart/chart_snapshot_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Chart  
**Consumers:** Chart Engine، Vision، Market Data، Market Structure، Drawing و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility
انتقال snapshot قابل اتکای هویت چارت، نماد، timeframe، viewport، geometry و generation به مصرف‌کنندگان.

## 2. Non-responsibilities
تفسیر بازار، تبدیل مختصات در UI adapter یا نگهداری drawing lifecycle.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Chart.
- Allowed consumers: Chart Engine، Vision، Market Data، Market Structure، Drawing و Validation..
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
stable identifiers، time/price primitives، evidence references و typed result.

## 5. Forbidden dependencies
وابستگی به MT5 internals، OCR engine، mouse/keyboard یا business logic.

## 6. Inputs and outputs
ورودی: verified chart observation. خروجی: ChartSnapshot با identity، geometry و freshness metadata.

## 7. Contract schema and invariants
chart_id، terminal/window identity refs، symbol، timeframe، viewport bounds، pixel geometry, scale, coordinate-space version, generation, observed_at و evidence_id.
- Required/optional fields, units, coordinate/time semantics, nullability and enum evolution must be explicit in the eventual schema.
- Unknown fields and unknown enum values follow a documented forward-compatibility policy; they must never be silently interpreted as a permissive default.
- No contract grants execution authority.

## 8. Errors and uncertainty
unknown/ambiguous identity، stale geometry، invalid bounds یا conflicting observation باید snapshot را invalid/unknown کند.
- Invalid, missing, stale or conflicting data returns typed contract failure or explicit UNKNOWN/ABSTAIN state.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
از account details و private terminal data اجتناب؛ raw screenshot فقط با Evidence Reference.
- Validate untrusted payloads at trust boundaries; bound sizes/depths; redact secrets and personal data.
- No credentials, account identifiers or order execution fields unless explicitly required by an approved future scope (not current scope).

## 10. State ownership and concurrency
immutable snapshot؛ هر zoom/scroll/resize/DPI/symbol/timeframe change generation را افزایش می‌دهد و mapping قبلی invalid می‌شود.
- Contract values are immutable; mutable state remains with the owning domain.
- Consumers must tolerate duplicate delivery/retry only where explicitly specified.

## 11. Lifecycle and compatibility
- Every contract has a stable ID, schema version, owner, producer/consumer register and deprecation policy.
- Breaking changes require a new major schema version, migration plan and consumer impact review.
- Additive changes require compatibility tests for old/new producers and consumers.

## 12. Requirement and CAP traceability
§§10, 16, 17, 25, 31, 33, 40–41؛ CAP-CHART-001/002؛ G-IDENTITY/G-FRESHNESS/G-PROVENANCE

## 13. Required tests
schema/serialization، geometry bounds، generation invalidation، stale snapshot، symbol/timeframe mismatch و real target adapter conformance.
Include producer/consumer contract tests, serialization round-trip, malformed payloads, boundary values, compatibility matrix, fuzz/property tests where applicable and negative authorization tests.

## 14. Acceptance evidence
snapshot fixtures با frame hash، terminal build، geometry metadata و exact commit.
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
مقایسه با typed API models در FastAPI/Pydantic؛ قبولی: geometry versioned و stale-safe.
Compare schema quality and validation discipline with Pydantic/FastAPI and lifecycle/observability practices with relevant reference projects. This is not a ranking claim; pass requires deterministic schema, compatibility and independently reproducible tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
