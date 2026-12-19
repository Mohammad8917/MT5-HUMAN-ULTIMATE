# CTR-012 — قرارداد اقدام بصری مجاز

**File:** `architecture/domains/03-contracts/interaction/authorized_action_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Interaction/Safety boundary  
**Consumers:** Safety، MT5 Interaction، Application و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف envelope برای یک اقدام بصری غیرمعاملاتی در MT5 با هدف مشخص، preconditions، مجوز انسانی یک‌بارمصرف و postcondition verification.

## 2. Explicit exclusions

اجرای اقدام، صدور/اعتبارسنجی مجوز، طراحی UI automation، معامله، تغییر حساب یا تبدیل command عمومی به action بصری.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Interaction/Safety boundary.
- Allowed consumers: Safety، MT5 Interaction، Application و Validation.
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable IDs، chart snapshot، authorization evidence و operation result.

## 5. Forbidden dependencies and behaviors
هرگونه BUY/SELL/CLOSE/MODIFY/NEW_ORDER/ONE_CLICK، auto approval، direct adapter handle یا action بدون target identity.

## 6. Inputs and outputs
ورودی: proposed allowed visual action و approval reference. خروجی: typed action envelope برای interaction owner.

## 7. Contract schema and invariants

CTR-012 is the only public contract that represents a proposed MT5 visual interaction. The enum is a closed allowlist; unknown values and aliases are denied.

**Allowed action enum (exact identifiers):**
- `switch_symbol`
- `switch_timeframe`
- `zoom_in`
- `zoom_out`
- `scroll`

**Forbidden action intent (including aliases and semantic equivalents):**
- `buy`, `sell`, `close`, `modify`, `new_order`, `one_click`
- Any order placement, position/account change, trading command, macro or arbitrary input sequence.

Required members:
- `action_id`: stable operation identity.
- `action_type`: exact allowlisted enum value; no free-form action name.
- `target_terminal_id`, `target_window_id`, and chart identity where relevant: bound to verified current identity.
- `expected_generation`: chart/window/viewport generation required by the action.
- `parameters`: action-specific typed parameters only; no generic command payload or raw adapter handle.
- `approval_ref`: one-operation human approval, scoped to action type, target, parameters and expiry.
- `precondition_evidence_ref`: fresh evidence supporting the target and preconditions.
- `postcondition_spec`: observable condition that must be checked after the action.
- `deadline` and `correlation_id`: bounded execution and audit linkage.

The contract carries an approval reference, not authority. Safety must validate current approval, target identity, scope, expiry and action allowlist immediately before input. `automated_order_execution=false` and `human_confirmation_required=true` are non-configurable invariants. No consent is inferred from silence, prior approval or a stale capture.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Missing/expired/replayed/mismatched approval, stale target/generation, unknown enum/alias, invalid parameters, failed precondition or unrecognized UI state => DENY/ABSTAIN before platform input. If input may have occurred but postcondition cannot be verified, operation outcome is UNKNOWN and dependent actions stop.

## 9. Security and privacy
human approval must be explicit, scoped, one-operation, time-limited؛ audit metadata بدون credential.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, attributes and execution scope.

## 10. State ownership and concurrency
immutable request; one-shot authorization; replay protection via nonce/operation ID; cancellation outcome explicit.
- Contract values are immutable; mutable state belongs to the domain owner.
- Idempotency, ordering, cancellation and deadline semantics must be explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact analysis, migration and deprecation window.
- Replay and retry behavior must be explicitly specified; no unbounded retry.

## 12. Requirement and CAP traceability

- Engineering Constitution §16 and PH-01 CAP-INT-001/002.
- PH-01 gates: G-SAFE, G-IDENTITY, G-AUTH, G-VERIFY, G-FRESHNESS, G-PRIVACY and G-TRACE.
- CAP-INT-001 directly validates authorization, allowlist and prohibited-action denial.
- CAP-INT-002 directly validates fault-injected postcondition verification and stop behavior.
- CAP-OPS-001 applies to action deadline, cancellation, recovery and resource cleanup.
- No other contract may broaden the allowlist or bypass CTR-012.

## 13. Required tests

1. Exhaustively test every allowed enum and every forbidden action/alias; unknown values must be rejected.
2. Assert buy/sell/close/modify/new_order/one_click and equivalent payloads cause zero platform input calls.
3. Reject missing, expired, revoked, replayed, wrong-target, wrong-parameter and wrong-scope approvals.
4. Race approval expiry/revocation and target/window/chart generation changes against authorization; stale or mismatched state must deny.
5. Prove one approval authorizes exactly one action and cannot be replayed or widened.
6. Verify fresh precondition evidence is bound to the exact terminal/window/chart and action parameters.
7. Fault-inject timeout, focus loss, unexpected dialog, partial input and missing postcondition; unknown outcome must stop further actions.
8. Prove no order/position/account-changing equivalent is expressible through action enum, parameters or aliases.
9. Run target-level Windows/MT5 conformance; mocks alone do not prove UI behavior.

## 14. Acceptance evidence
authorization audit event، request hash، target identity evidence، pre/post captures و test artifacts.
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

Compare only scoped capability authorization and typed request validation patterns. This is not a claim of equivalent UI automation or a ranking. Acceptance is determined by the exhaustive deny/allow tests and real target evidence in §13.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
