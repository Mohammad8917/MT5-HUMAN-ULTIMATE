# CTR-034 — قرارداد سیگنال خاموش‌سازی

**File:** `architecture/domains/03-contracts/runtime/shutdown_signal_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، Platform، adapters، event subscriptions و تمام resource owners.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف سیگنال shutdown/cancellation با reason، deadline، propagation و completion acknowledgment برای توقف ایمن اجزا.

## 2. Explicit exclusions
ارسال OS signal، orchestrator یا force-kill resource.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، Platform، adapters، event subscriptions و تمام resource owners..
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
stable IDs، cancellation/deadline primitives و resource lifecycle contract.

## 5. Forbidden dependencies
silent cancellation، unbounded shutdown، swallowing cleanup errors یا accepting new work after shutdown begins.

## 6. Inputs and outputs
ورودی: shutdown request/reason/deadline. خروجی: immutable signal و component acknowledgments.

## 7. Contract schema and invariants
shutdown_id، reason، initiated_at، deadline، scope، phase و completion/cleanup status.
- Field types, bounds, state transitions, timestamps and completion semantics must be explicit.
- No resource or operation may be treated as successful solely because no exception was observed.

## 8. Errors and uncertainty
deadline exceeded و incomplete cleanup باید UNKNOWN/FAILED گزارش شود؛ success فقط با acknowledgments لازم.
- Preserve UNKNOWN, partial completion, timeout, cancellation and cleanup failure as distinct outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
signal metadata نباید secret/PII داشته باشد؛ logs redacted.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
idempotent broadcast، monotonic phase transitions، bounded waits، cancellation propagation و deterministic ordering.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- Cross-cutting gates: G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- Primary CAP links: §§8, 10, 26–27, 40؛ CAP-OPS-001؛ G-LIFECYCLE.

## 13. Required tests
repeated signal، concurrent shutdown callers، blocked worker, deadline expiry، cleanup failure, new-work rejection and leak tests.
Include state-machine, fault-injection, concurrency, timeout, cancellation, leak, compatibility and negative-path tests as applicable.

## 14. Acceptance evidence
shutdown trace, acknowledgments, resource leak report, exact build/environment.
Evidence must bind to contract version/hash, exact commit/build/environment, target identity where relevant, test layer, expected/actual results, artifacts and verifier.

## 15. Release gates
- No unbounded task/resource lifetime or silent cleanup failure.
- UNKNOWN or stale prerequisites cannot become READY/SUCCESS.
- All mandatory consumers pass compatibility and fault tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
مقایسه با structured concurrency and graceful shutdown patterns؛ قبولی: shutdown bounded, observable and repeatable.
Compare lifecycle rigor with Python resource management, SQLAlchemy session lifecycle and OpenTelemetry runtime conventions as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
