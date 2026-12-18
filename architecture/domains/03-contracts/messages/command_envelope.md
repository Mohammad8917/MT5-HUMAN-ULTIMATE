# CTR-013 — پاکت فرمان

**File:** `architecture/domains/03-contracts/messages/command_envelope.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Messages  
**Consumers:** Application، command handlers و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف command envelope برای درخواست تغییر state با idempotency، actor, scope, correlation و deadline.

## 2. Explicit exclusions
اجرای command، orchestration یا ایجاد دسترسی به adapter.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Messages.
- Allowed consumers: Application، command handlers و Validation..
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable identifiers، authorization reference، trace context و result contract.

## 5. Forbidden dependencies and behaviors
command فاقد authorization در مسیر sensitive، command عمومی بدون schema، transport-specific payload و implicit retry.

## 6. Inputs and outputs
ورودی: typed command. خروجی: immutable envelope با command ID و execution metadata.

## 7. Contract schema and invariants
command_id، type/version، actor/scope، issued_at، deadline، idempotency_key، correlation/causation و payload ref.
- Types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts carry data/authority only within their declared scope; no implicit privilege.

## 8. Errors and uncertainty
expired/duplicate/unknown command، invalid scope و forbidden operation typed rejection می‌گیرند.
- Invalid, stale, unauthorized or unverifiable data must yield explicit typed outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN are distinct and must not be collapsed.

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
- Engineering Constitution §§2, 8, 10, 16, 24–27, 35, 40–41 as applicable.
- Cross-cutting gates: G-SAFE, G-IDENTITY, G-AUTH, G-VERIFY, G-PRIVACY, G-TRACE.
- CAP links: §§10, 16, 24, 26, 35, 40؛ CAP-INT-001/002؛ G-AUTH/G-TRACE.

## 13. Required tests
duplicate/replay, deadline, invalid scope, forbidden command, serialization, version compatibility و correlation tests.
Include schema/serialization, boundary, negative authorization, idempotency, concurrency and compatibility tests as applicable.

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
مقایسه با command models در FastAPI/Pydantic؛ قبولی: typed, scoped, idempotent و امن.
Compare typed contract design with Pydantic/FastAPI and observability conventions with OpenTelemetry; this is not a ranking claim. Pass requires deterministic schemas and reproducible independent tests.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
