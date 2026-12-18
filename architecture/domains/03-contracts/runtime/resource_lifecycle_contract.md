# CTR-032 — قرارداد چرخه عمر resource

**File:** `architecture/domains/03-contracts/runtime/resource_lifecycle_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Platform، Observation، Terminal، Persistence، Application و resource owners.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف ownership، acquire/use/release، timeout، cancellation، cleanup و leak prevention برای resourceهای runtime.

## 2. Explicit exclusions
ساخت resourceهای concrete، انتخاب thread/process pool یا مدیریت OS handle.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Platform، Observation، Terminal، Persistence، Application و resource owners..
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
bounded work، operation result، cancellation/deadline و stable identifiers.

## 5. Forbidden dependencies
resource بدون owner، implicit global, destructor-only cleanup، unbounded lifetime یا use-after-close.

## 6. Inputs and outputs
ورودی: resource acquisition intent و lifecycle policy. خروجی: resource lease/handle contract و close outcome.

## 7. Contract schema and invariants
resource_id، owner، scope، state machine، acquired_at، deadline، close reason، cleanup result و generation.
- Field types, bounds, state transitions, timestamps and completion semantics must be explicit.
- No resource or operation may be treated as successful solely because no exception was observed.

## 8. Errors and uncertainty
double close idempotent؛ use-after-close، leaked resource و cleanup failure باید detectable باشند.
- Preserve UNKNOWN, partial completion, timeout, cancellation and cleanup failure as distinct outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct acceptance states.

## 9. Security and privacy
resource permissions least privilege؛ handles/paths/credentials در diagnostics redacted.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
structured lifetime، deterministic release، cancellation-safe cleanup، concurrency ownership و no hidden daemon tasks.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- Cross-cutting gates: G-IDENTITY, G-AUTH, G-LIFECYCLE, G-PRIVACY and G-TRACE.
- Primary CAP links: §§8, 10, 26–27, 40؛ CAP-OPS-001؛ G-LIFECYCLE/G-PRIVACY.

## 13. Required tests
acquire/release ordering، double close، cancellation during acquire/use/release، leak detection، shutdown timeout، concurrent access و fault cleanup tests.
Include state-machine, fault-injection, concurrency, timeout, cancellation, leak, compatibility and negative-path tests as applicable.

## 14. Acceptance evidence
resource lifecycle traces، handle/task leak reports، fault injection and target evidence.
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
مقایسه با SQLAlchemy resource/session lifecycle و Python structured resource management؛ قبولی: bounded, deterministic, leak-tested.
Compare lifecycle rigor with Python resource management, SQLAlchemy session lifecycle and OpenTelemetry runtime conventions as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
