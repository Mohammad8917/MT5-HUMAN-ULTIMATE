# CTR-012 — قرارداد اقدام بصری مجاز

**File:** `architecture/domains/03-contracts/interaction/authorized_action_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Interaction/Safety boundary  
**Consumers:** Safety، MT5 Interaction، Application و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف درخواست اقدام بصری محدود، هدف مشخص، authorization reference، preconditions و postcondition verification reference؛ بدون سفارش.

## 2. Explicit exclusions
اجرا یا اعطای مجوز، طراحی UI automation، معامله یا تغییر حساب.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Interaction/Safety boundary.
- Allowed consumers: Safety، MT5 Interaction، Application و Validation..
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable IDs، chart snapshot، authorization evidence و operation result.

## 5. Forbidden dependencies and behaviors
هرگونه BUY/SELL/CLOSE/MODIFY/NEW_ORDER/ONE_CLICK، auto approval، direct adapter handle یا action بدون target identity.

## 6. Inputs and outputs
ورودی: proposed allowed visual action و approval reference. خروجی: typed action envelope برای interaction owner.

## 7. Contract schema and invariants
action ID، allowlisted action enum، target terminal/window/chart identity، expected state/generation، approval ID/scope/expiry و verification requirement.
- Types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts carry data/authority only within their declared scope; no implicit privilege.

## 8. Errors and uncertainty
missing/expired/mismatched approval، stale identity، forbidden enum یا unknown precondition => DENY/ABSTAIN.
- Invalid, stale, unauthorized or unverifiable data must yield explicit typed outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN are distinct and must not be collapsed.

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
- Engineering Constitution §§2, 8, 10, 16, 24–27, 35, 40–41 as applicable.
- Cross-cutting gates: G-SAFE, G-IDENTITY, G-AUTH, G-VERIFY, G-PRIVACY, G-TRACE.
- CAP links: §§2, 10, 16, 24, 26, 30, 35, 40–41؛ CAP-INT-001/002؛ G-SAFE/G-IDENTITY/G-AUTH/G-VERIFY.

## 13. Required tests
allowlist exhaustive tests، forbidden action unreachable tests، expired/replayed approval، wrong target، stale generation، no implicit consent.
Include schema/serialization, boundary, negative authorization, idempotency, concurrency and compatibility tests as applicable.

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
مقایسه با capability-security contracts و FastAPI typed request validation؛ قبولی: fail-closed, human-confirmed, no order semantics.
Compare typed contract design with Pydantic/FastAPI and observability conventions with OpenTelemetry; this is not a ranking claim. Pass requires deterministic schemas and reproducible independent tests.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
