# CTR-001 — قرارداد پیشنهاد تحلیل

**File:** `architecture/domains/03-contracts/analysis/analysis_proposal_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Analysis  
**Consumers:** Market Structure، Intelligence، Drawing proposal consumer، Application و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility

تعریف پیشنهاد تحلیل توصیفی و قابل بازبینی بر پایه شواهد بصری تازه، با scope زمانی، rulebook version، uncertainty و abstention؛ بدون توصیه معامله یا اختیار اجرا.

## 2. Non-responsibilities
اجرای تحلیل، تولید سیگنال buy/sell، صدور مجوز تعامل یا نگهداری state بازار.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Analysis.
- Allowed consumers: Market Structure، Intelligence، Drawing proposal consumer، Application و Validation.
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
primitiveهای شناسه/زمان/نتیجه، Evidence Reference و Chart Snapshot contracts.

## 5. Forbidden dependencies
وابستگی به implementation دامنه، MT5 adapter، OS input، قیمت خارجی یا execution authority.

## 6. Inputs and outputs
ورودی: تحلیل ساخت‌یافته و evidence references. خروجی: AnalysisProposal versioned و immutable با scope و limitations.

## 7. Contract schema and invariants

Required members:
- `proposal_id`: stable proposal identity.
- `symbol`, `timeframe` and `chart_generation`: exact analysis scope from a verified CTR-002 snapshot.
- `evidence_refs` and `provenance_refs`: source frames and derivation chain for every material claim.
- `rulebook_id` and `rulebook_version`: exact approved descriptive-analysis rules.
- `observed_facts`: evidence-backed facts distinct from interpretations.
- `candidate_zones`: typed candidate regions with anchors, status, invalidation and evidence; Order Block/FVG remain candidates until independently validated.
- `timeframe_findings`: independent findings per timeframe; no hidden aggregation of unobserved data.
- `confluence_and_conflict`: explicit support and contradiction references.
- `confidence_components`: named components with scale/calibration metadata; no uncalibrated probability claim.
- `limitations` and `abstention_reason`: mandatory when evidence is incomplete, stale or conflicting.
- `created_at`: timezone-aware UTC instant.

The proposal is descriptive only. It must not contain BUY/SELL/entry/exit/position-size/order fields, execute commands, or grant authorization. No external market data, hidden candles, tick history or off-viewport facts may be claimed unless a separate approved evidence source exists (none is assumed here).


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing/stale evidence, look-ahead risk, timeframe conflict, uncalibrated confidence, unsupported pattern semantics or contradictory observations must produce ABSTAIN/UNKNOWN or a typed rejection. No forced classification or silent confidence coercion.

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

- Engineering Constitution §§10, 16, 25–29, 30, 32, 40–41.
- PH-01 G-FRESHNESS, G-PROVENANCE, G-VERIFY and G-TRACE.
- CAP-INTEL-001..004 directly govern descriptive market-structure/intelligence capabilities; CAP-VAL-001 governs independent acceptance.
- CTR-001 defines proposal payload only; Market Structure/Intelligence own the rules and calculations; CTR-012 owns any separately authorized visual action.

## 13. Required tests

1. Require every material fact/zone to link to source evidence and provenance.
2. Reject mismatched symbol/timeframe/chart generation and stale source evidence.
3. Test no-look-ahead and viewport-boundary rules using independently labeled fixtures.
4. Verify candidate zones are not silently promoted to confirmed facts.
5. Verify per-timeframe findings remain separate and MTF synthesis records conflicts/limitations.
6. Test confidence metadata; uncalibrated values cannot be described as probability or used as calibrated thresholds.
7. Prove the schema contains no trading recommendation, order, position or execution authority fields.
8. Test abstention for incomplete, contradictory, unreadable and unsupported evidence.
9. Verify deterministic serialization, rulebook version and complete provenance.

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

Compare typed evidence-backed proposal models with Pydantic and domain rule traceability with reproducible analysis pipelines. This is not a ranking claim; acceptance requires independent fixtures, abstention and no-trading-field tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
