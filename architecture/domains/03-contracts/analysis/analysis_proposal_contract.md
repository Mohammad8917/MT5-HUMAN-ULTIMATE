# CTR-001 — قرارداد پیشنهاد تحلیل

**File:** `architecture/domains/03-contracts/analysis/analysis_proposal_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Analysis  
**Consumers:** Market Structure، Intelligence، Drawing proposal consumer، Application و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility
تعریف payload مستقل از UI برای پیشنهاد تحلیل توصیفی، شواهد مبنا، scope، uncertainty و تصمیم abstain؛ بدون اختیار اجرا یا توصیه معامله.

## 2. Non-responsibilities
اجرای تحلیل، تولید سیگنال buy/sell، صدور مجوز تعامل یا نگهداری state بازار.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Analysis.
- Allowed consumers: Market Structure، Intelligence، Drawing proposal consumer، Application و Validation..
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
primitiveهای شناسه/زمان/نتیجه، Evidence Reference و Chart Snapshot contracts.

## 5. Forbidden dependencies
وابستگی به implementation دامنه، MT5 adapter، OS input، قیمت خارجی یا execution authority.

## 6. Inputs and outputs
ورودی: تحلیل ساخت‌یافته و evidence references. خروجی: AnalysisProposal versioned و immutable با scope و limitations.

## 7. Contract schema and invariants
proposal_id، symbol/timeframe، chart/evidence generation، rulebook version، events/zones، alternatives، confidence components، abstention reason و source references؛ هیچ order field وجود ندارد.
- Required/optional fields, units, coordinate/time semantics, nullability and enum evolution must be explicit in the eventual schema.
- Unknown fields and unknown enum values follow a documented forward-compatibility policy; they must never be silently interpreted as a permissive default.
- No contract grants execution authority.

## 8. Errors and uncertainty
invalid/stale evidence، conflicting timeframe، unsupported semantics و missing provenance باید typed rejection یا abstention بسازند.
- Invalid, missing, stale or conflicting data returns typed contract failure or explicit UNKNOWN/ABSTAIN state.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
مقادیر حساب/credential در قرارداد ممنوع؛ evidence references حداقل داده لازم را افشا کنند.
- Validate untrusted payloads at trust boundaries; bound sizes/depths; redact secrets and personal data.
- No credentials, account identifiers or order execution fields unless explicitly required by an approved future scope (not current scope).

## 10. State ownership and concurrency
immutable value object؛ no shared mutable collections؛ serialization deterministic.
- Contract values are immutable; mutable state remains with the owning domain.
- Consumers must tolerate duplicate delivery/retry only where explicitly specified.

## 11. Lifecycle and compatibility
- Every contract has a stable ID, schema version, owner, producer/consumer register and deprecation policy.
- Breaking changes require a new major schema version, migration plan and consumer impact review.
- Additive changes require compatibility tests for old/new producers and consumers.

## 12. Requirement and CAP traceability
§§10, 16, 25, 30, 32, 40–41؛ CAP-INTEL-001..004؛ G-PROVENANCE؛ G-TRACE

## 13. Required tests
schema validation، round-trip، unknown fields، stale generation، contradictory evidence، abstention و no-trading-field tests.
Include producer/consumer contract tests, serialization round-trip, malformed payloads, boundary values, compatibility matrix, fuzz/property tests where applicable and negative authorization tests.

## 14. Acceptance evidence
schema version/hash، golden payloads، producer/consumer contract test results و evidence links.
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
مقایسه با Pydantic/FastAPI schema contracts؛ قبولی: typed, versioned, provenance-complete و فاقد execution semantics.
Compare schema quality and validation discipline with Pydantic/FastAPI and lifecycle/observability practices with relevant reference projects. This is not a ranking claim; pass requires deterministic schema, compatibility and independently reproducible tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
