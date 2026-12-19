# CTR-013 — پاکت فرمان

**File:** `architecture/domains/03-contracts/messages/command_envelope.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Messages  
**Consumers:** Application، command handlers و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف metadata envelope برای یک درخواست تغییر state در لایه Application؛ بدون اجرای command و بدون اعطای مجوز یا اختیار تعامل بصری.

## 2. Explicit exclusions

نمایش اقدام UI/MT5، صدور یا اعتبارسنجی approval، اجرای handler، broker/transport یا تعریف business command اختصاصی.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Messages.
- Allowed consumers: Application، command handlers و Validation.
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable identifiers، authorization reference، trace context و result contract.

## 5. Forbidden dependencies and behaviors
command فاقد authorization در مسیر sensitive، command عمومی بدون schema، transport-specific payload و implicit retry.

## 6. Inputs and outputs
ورودی: typed command. خروجی: immutable envelope با command ID و execution metadata.

## 7. Contract schema and invariants

CTR-013 is generic command metadata. It is not a visual-action contract and MUST NOT be used to represent MT5 mouse/keyboard input, an order, an account mutation or any action prohibited by the product boundary.

Required members:
- `command_id`: stable command identity.
- `command_type` and `schema_version`: registered command schema; never free-form executable names.
- `actor_ref`: authenticated actor identity reference, not a caller-supplied display string.
- `scope_ref`: declared domain/resource scope.
- `issued_at`: timezone-aware UTC instant.
- `deadline`: explicit absolute UTC expiry and/or a bounded monotonic execution budget at the runtime boundary; the contract must not compare monotonic values across processes.
- `idempotency_key`: scoped to command type + actor/resource + declared retention window; not a global exactly-once promise.
- `correlation_id` and optional `causation_id`: causal linkage only, never authorization.
- `payload`: registered typed command payload with bounded size/depth and schema version.
- `approval_ref`: optional reference only when a command's own policy requires approval; the command envelope never validates or grants it.

A handler must independently validate actor, scope, deadline, idempotency and authorization before any side effect. For visual MT5 interaction, the only permitted representation is CTR-012.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown command type/schema, invalid scope, expired deadline, duplicate with conflicting payload, missing required approval reference or prohibited action intent is a typed rejection before side effects. If a side effect may have occurred and final state is not known, the result must be UNKNOWN rather than FAILED or SUCCEEDED.

## 9. Security and privacy
actor identity حداقلی و redacted؛ هیچ secret یا order action مجاز نیست.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, attributes and execution scope.

## 10. State ownership and concurrency
at-most-once effect از طریق idempotency contract؛ duplicate delivery semantics explicit.
- Contract values are immutable; mutable state belongs to the domain owner.
- Idempotency, ordering, cancellation and deadline semantics must be explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact analysis, migration and deprecation window.
- Replay and retry behavior must be explicitly specified; no unbounded retry.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 24–27, 35, 38–41 as applicable.
- PH-01 gates: G-SAFE, G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001 covers command lifecycle, deadline, cancellation and cleanup.
- CAP-QUAL-001 covers reproducible contract/architecture tests; CAP-VAL-001 covers independent acceptance.
- CAP-INT-001/002 apply only to CTR-012 visual action authorization and post-action verification, not to this generic command envelope.

## 13. Required tests

1. Reject unregistered command types, unknown schema versions and malformed typed payloads.
2. Verify actor and scope binding; a caller-supplied actor label cannot establish identity.
3. Test deadline expiry before dispatch and during execution; preserve unknown side-effect state.
4. Test idempotency for same key/same payload, same key/different payload, key reuse outside scope and concurrent duplicates.
5. Verify command envelope alone never authorizes a side effect.
6. Prove visual UI actions and prohibited order intents cannot be expressed through this generic envelope; they must be rejected or routed to the separately governed CTR-012 boundary.
7. Verify UTC-aware issued_at, monotonic runtime deadline measurement and correlation propagation.
8. Test cancellation, timeout, partial effect and recovery semantics with fault injection.

## 14. Acceptance evidence
command schema hash، idempotency test report، authorization references و commit evidence.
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

Compare typed request-envelope discipline with Pydantic/FastAPI. The command envelope is not a security/authorization mechanism and not a UI action model. This is a review rubric, not a ranking claim.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
