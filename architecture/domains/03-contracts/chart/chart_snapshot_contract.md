# CTR-002 — قرارداد snapshot چارت

**File:** `architecture/domains/03-contracts/chart/chart_snapshot_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Chart  
**Consumers:** Chart Engine، Vision، Market Data، Market Structure، Drawing و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility

تعریف snapshot تغییرناپذیر و evidence-bound از هویت چارت و viewport قابل مشاهده، شامل coordinate frame، geometry، generation و freshness.

## 2. Non-responsibilities
تفسیر بازار، تبدیل مختصات در UI adapter یا نگهداری drawing lifecycle.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Chart.
- Allowed consumers: Chart Engine، Vision، Market Data، Market Structure، Drawing و Validation.
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
stable identifiers، time/price primitives، evidence references و typed result.

## 5. Forbidden dependencies
وابستگی به MT5 internals، OCR engine، mouse/keyboard یا business logic.

## 6. Inputs and outputs
ورودی: verified chart observation. خروجی: ChartSnapshot با identity، geometry و freshness metadata.

## 7. Contract schema and invariants

Required members:
- `chart_id`: stable chart identity.
- `terminal_identity_ref` and `window_identity_ref`: verified target identity references; never raw HWND/PID as public authority.
- `symbol` and `timeframe`: exact visible chart labels with verification state; ambiguity is UNKNOWN.
- `viewport`: visible time/price bounds only; no claim about candles or data outside the captured viewport.
- `chart_area_rect`: rectangle in a named coordinate frame.
- `coordinate_space_id` and `coordinate_space_version`: exact origin, axis direction and unit semantics.
- `pixel_geometry`: width/height in physical or logical pixels, with explicit DPI scale and conversion version.
- `price_scale` and `time_scale`: explicit visible-axis mapping metadata; unsupported/ambiguous scale is UNKNOWN.
- `generation`: monotonic chart/viewport generation for this target identity.
- `observed_at`: timezone-aware UTC instant.
- `evidence_ref`: CTR-009 source frame/reference.
- `freshness_policy_ref`: policy defining expiry and invalidation.

Any zoom, scroll, resize, DPI change, chart switch, symbol/timeframe change or target-window identity change invalidates prior coordinate mappings and increments/replaces generation. Snapshot is immutable; consumers cannot patch geometry. No external market data, hidden chart data or off-viewport values are implied.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown symbol/timeframe, ambiguous target identity, stale generation, unsupported coordinate transform, invalid axis scale or contradictory evidence makes the snapshot UNKNOWN/invalid. No coordinate action may use an expired or mismatched snapshot.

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

- Engineering Constitution §§10, 16, 17, 25, 31, 33, 40–41.
- PH-01 G-IDENTITY, G-FRESHNESS, G-PROVENANCE and G-TRACE.
- CAP-CHART-001/002 directly cover chart identity, viewport and coordinate mapping; CAP-OPS-001 covers capture/resource lifecycle.
- The snapshot contract contains only visible UI-derived state; it does not assert hidden history or external market data.

## 13. Required tests

1. Validate terminal/window identity references against fresh target evidence.
2. Reject unknown/ambiguous symbol and timeframe; no guessed fallback.
3. Validate viewport bounds and coordinate rectangle against the source frame dimensions.
4. Test origin, axis direction, unit and DPI conversion; mismatched coordinate_space_version must reject mapping.
5. Change zoom, scroll, resize, DPI, symbol, timeframe and window identity; prove previous generation/mapping is invalidated.
6. Reject stale evidence and contradictory geometry.
7. Prove no data outside visible viewport is represented as observed.
8. Test serialization, schema version compatibility and exact frame-hash provenance.
9. Run target-level Windows/MT5 capture conformance; mocks alone do not prove UI geometry.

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

Compare typed snapshot validation with Pydantic and chart/coordinate evidence handling with the relevant platform/vision standards. This is not a ranking claim; acceptance requires target evidence, coordinate-frame tests and freshness invalidation.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
