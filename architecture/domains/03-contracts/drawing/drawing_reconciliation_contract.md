# CTR-003 — قرارداد تطبیق چرخه عمر ترسیم

**File:** `architecture/domains/03-contracts/drawing/drawing_reconciliation_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Drawing  
**Consumers:** Drawing، Chart Engine (geometry producer)، Analysis Tools (catalog metadata)، Interaction (executor) و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Contract stability:** Public contract; schema versioning and compatibility policy are mandatory.

## 1. Single responsibility

تعریف قرارداد مالکیت و reconciliation objectهای ترسیمی با identity، ownership proof، chart generation، anchors و state transitions؛ بدون اجرای input.

## 2. Non-responsibilities
اجرای mouse/keyboard، انتخاب ابزار بومی، chart geometry ownership یا اعطای authorization.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Drawing.
- Allowed consumers: Drawing، Chart Engine (geometry producer)، Analysis Tools (catalog metadata)، Interaction (executor) و Validation.
- Producers may create values only through the approved schema; consumers must not depend on private implementation details.

## 4. Allowed dependencies
chart snapshot، stable identifiers، evidence reference، typed operation result و drawing primitives.

## 5. Forbidden dependencies
وابستگی مستقیم به Interaction internals، MT5 UI automation، ابزار custom/EX5، market data خارج viewport یا ownership inference از شباهت بصری.

## 6. Inputs and outputs
ورودی: observed object state و managed-object intent. خروجی: reconciliation decision با object identity و state transition.

## 7. Contract schema and invariants

Required members:
- `object_id`: stable identity for a managed drawing; must not be inferred solely from visual similarity.
- `chart_identity_ref` and `chart_generation`: exact chart snapshot scope.
- `object_kind`: registered drawing type.
- `anchors`: typed time/price or screen-space anchors with coordinate-space version and evidence.
- `style_ref`: registered style metadata; rendering implementation remains outside this contract.
- `ownership`: SYSTEM_OWNED, USER_OWNED or UNKNOWN.
- `ownership_evidence_ref`: required before any mutation of a SYSTEM_OWNED object.
- `lifecycle_state`: OBSERVED, PROPOSED, APPLIED, STALE, CONFLICT or REMOVED.
- `object_version`: optimistic concurrency version.
- `observed_at` and `evidence_ref`: UTC observation time and CTR-009 reference.

Safety invariants:
- UNKNOWN ownership is immutable and non-mutable; it cannot be promoted to SYSTEM_OWNED by similarity, naming or location.
- USER_OWNED objects are never modified or deleted by automated reconciliation.
- A mutation proposal requires verified SYSTEM_OWNED identity, matching chart generation, valid anchors and current object_version.
- Any concurrent change, stale geometry or ownership conflict aborts mutation and yields CONFLICT/UNKNOWN.
- The contract does not grant authorization or execute mouse/keyboard input; the Interaction owner performs only separately approved visual actions.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing ownership evidence, unknown owner, stale chart generation, ambiguous anchor or version conflict => no mutation proposal. UNKNOWN remains immutable. A user-owned object must never be treated as system-owned by default.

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

- Engineering Constitution §§16, 24–26, 31, 33–34, 40–41.
- PH-01 G-OWNERSHIP, G-AUTH, G-VERIFY, G-PROVENANCE and G-TRACE.
- CAP-DRAW-001 and CAP-TOOLS-003 apply only to drawing ownership/reconciliation and tool-catalog boundaries.
- Interaction execution and human approval remain outside this contract and are governed by CTR-012/Safety.

## 13. Required tests

1. Test all ownership states; UNKNOWN and USER_OWNED must never produce a mutation/delete proposal.
2. Reject SYSTEM_OWNED mutation without current ownership_evidence_ref.
3. Reject duplicate object IDs and ambiguous visual matches.
4. Test every lifecycle transition and reject illegal transitions.
5. Change chart generation, anchors or object_version concurrently; require STALE/CONFLICT and no mutation.
6. Verify anchor coordinates use the declared coordinate_space_version from CTR-002.
7. Verify deletion/removal is allowed only for proven SYSTEM_OWNED objects and a separate authorized visual action.
8. Test serialization, provenance, redaction and target-level reconciliation evidence.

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

Compare explicit ownership and reconciliation with typed state-machine design and Pydantic validation. This is not a ranking claim; acceptance requires ownership-negative tests and real chart-generation evidence.

## 18. Open decisions
- Exact serialization format, schema registry/version policy and compatibility window require approval if not fixed by normative sources.
- Numeric payload bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
