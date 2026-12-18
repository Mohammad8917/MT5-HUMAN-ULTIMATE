# CTR-003 — قرارداد تطبیق چرخه عمر ترسیم

**File:** `architecture/domains/03-contracts/drawing/drawing_reconciliation_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Drawing  
**Consumers:** Drawing، Chart Engine (geometry producer)، Analysis Tools (catalog metadata)، Interaction (executor) و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility
تعریف قرارداد مالک Drawing برای هویت پایدار object، ownership evidence، anchors، style، lifecycle و reconciliation state.

## 2. Non-responsibilities
اجرای mouse/keyboard، انتخاب ابزار بومی، chart geometry ownership یا اعطای authorization.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Drawing.
- Allowed consumers: Drawing، Chart Engine (geometry producer)، Analysis Tools (catalog metadata)، Interaction (executor) و Validation..
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
chart snapshot، stable identifiers، evidence reference، typed operation result و drawing primitives.

## 5. Forbidden dependencies
وابستگی مستقیم به Interaction internals، MT5 UI automation، ابزار custom/EX5، market data خارج viewport یا ownership inference از شباهت بصری.

## 6. Inputs and outputs
ورودی: observed object state و managed-object intent. خروجی: reconciliation decision با object identity و state transition.

## 7. Contract schema and invariants
system_object_id، chart identity/generation، symbol/timeframe، kind، anchors، style، ownership enum SYSTEM_OWNED/USER_OWNED/UNKNOWN، evidence refs، lifecycle state و uncertainty.
- Required/optional fields, units, coordinate/time semantics, nullability and enum evolution must be explicit in the eventual schema.
- Unknown fields and unknown enum values follow a documented forward-compatibility policy; they must never be silently interpreted as a permissive default.
- No contract grants execution authority.

## 8. Errors and uncertainty
UNKNOWN ownership immutable؛ conflicting identity، stale geometry یا unverified anchor => no mutation proposal.
- Invalid, missing, stale or conflicting data returns typed contract failure or explicit UNKNOWN/ABSTAIN state.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
حفاظت از user objects؛ قرارداد هیچ raw account data یا execution token ندارد.
- Validate untrusted payloads at trust boundaries; bound sizes/depths; redact secrets and personal data.
- No credentials, account identifiers or order execution fields unless explicitly required by an approved future scope (not current scope).

## 10. State ownership and concurrency
immutable state transition; reconciliation optimistic version check؛ concurrent modifications cause conflict/UNKNOWN.
- Contract values are immutable; mutable state remains with the owning domain.
- Consumers must tolerate duplicate delivery/retry only where explicitly specified.

## 11. Lifecycle and compatibility
- Every contract has a stable ID, schema version, owner, producer/consumer register and deprecation policy.
- Breaking changes require a new major schema version, migration plan and consumer impact review.
- Additive changes require compatibility tests for old/new producers and consumers.

## 12. Requirement and CAP traceability
§§16, 24–26, 31, 33–34, 40–41؛ CAP-DRAW-001/CAP-TOOLS-003؛ G-OWNERSHIP/G-AUTH/G-VERIFY

## 13. Required tests
ownership matrix، duplicate IDs، concurrent object changes، unknown ownership denial، stale geometry، anchor validity و round-trip tests.
Include producer/consumer contract tests, serialization round-trip, malformed payloads, boundary values, compatibility matrix, fuzz/property tests where applicable and negative authorization tests.

## 14. Acceptance evidence
sanitized before/after object evidence، stable ID, chart generation، ownership proof و postcondition artifact.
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
مقایسه با lifecycle contracts در SQLAlchemy و strict data models در Pydantic؛ قبولی: ownership explicit و UNKNOWN غیرقابل تغییر.
Compare schema quality and validation discipline with Pydantic/FastAPI and lifecycle/observability practices with relevant reference projects. This is not a ranking claim; pass requires deterministic schema, compatibility and independently reproducible tests.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
