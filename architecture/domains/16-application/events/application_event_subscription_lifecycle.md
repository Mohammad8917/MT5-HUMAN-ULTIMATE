# Application Event Subscription Lifecycle

- **Specification ID:** APP-EVT-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify application ownership and lifecycle for subscriptions to approved internal domain events: registration, activation, cancellation, disposal and observable failure.

## Non-responsibilities
No event bus implementation, domain event schema authoring, durable message broker, exactly-once delivery guarantee, or business decision logic. Event producers own event meaning/version; the event infrastructure owns transport semantics.

## Contract
A subscription declares consumer ID, event type/schema version, handler contract, scope, correlation context, bounded concurrency/backpressure policy and cancellation/disposal handle. Reject unknown schema versions and handlers outside approved dependency boundaries.

## Lifecycle
CREATED → REGISTERED → ACTIVE → DRAINING → DISPOSED; terminal alternatives FAILED/CANCELLED. Registration is explicit and idempotent within a declared identity scope. Disposal prevents new callbacks, drains only within bounded policy and releases resources. Repeated start/stop cannot leak handlers or duplicate registration.

## Delivery and failure semantics
Assume at-least-once or best-effort only if the underlying event contract states so; never infer exactly-once. Consumers must define idempotency/deduplication where replay is possible. Handler exceptions are classified, correlated and handled by explicit retry/dead-letter/stop policy; no silent drop. Backpressure and queue bounds are explicit. Event ordering is only guaranteed where the transport contract proves it.

## Security and privacy
Validate event schema and producer identity; treat payloads as untrusted. Do not log sensitive event payloads. Event subscription cannot create authorization or bypass safety gates.

## Domain CAPs and contracts
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001. Contracts: CT-ENG-001 and CTR-005/CTR-006/CTR-007/CTR-008 event envelope/version/subscription lifecycle contracts where defined in 03-contracts.

## Mandatory architectural invariants
- Application coordinates published contracts and never owns another domain's semantic logic or private implementation.
- No MT5 Python API, MQL5 bridge, broker/external market data, hidden tick/depth/history, order execution or trading recommendation.
- automated_order_execution=false and human_confirmation_required=true remain mandatory.
- buy/sell/close/modify/new_order/one_click and aliases are forbidden, including through future extensions.
- Unknown identity, stale evidence, uncertain ownership, denied/expired approval or unverified outcome stops dependent work.
- Explicit typed contracts, request IDs, correlation, deadlines, cancellation, bounded resources and deterministic cleanup are mandatory.
- No global mutable state; immutable request/result snapshots. No reliance on the GIL for correctness.
- Sensitive screenshots/OCR/window data are minimized, access-controlled, redacted and retained only under approved policy.

## Traceability
- **41-item requirements:** Sections 17, 24 and 27 as applicable; Section 25 for evidence/time; Section 35 for prohibitions; advanced Level 4 requirements remain normative.
- **CAPs:** as explicitly listed below; CAP-OPS-001 and CAP-VAL-001 are cross-cutting where applicable.
- **Contracts:** 03-contracts and domain-owned contracts named below. No new contract ID is invented here.

## Required verification
Architecture boundary/no-cycle tests; state and contract tests; negative and fault injection; cancellation, timeout, restart and shutdown; security/privacy redaction; real adapter integration for runtime claims.

## Acceptance evidence
Exact commit, configuration, contract/schema versions, reproducible test outputs, fault transcripts, evidence hashes and independent review. Mocks cannot prove target runtime behavior.

## Benchmark rubric
Relevant practices from Django, FastAPI, Pydantic, SQLAlchemy, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.