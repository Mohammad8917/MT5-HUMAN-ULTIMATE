# Capability Lifecycle States

- **Specification ID:** APP-LIFE-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define application-level lifecycle vocabulary and orchestration rules for capability availability and operational readiness. It does not define whether a capability is semantically accepted.

## State model
Availability disposition: SUPPORTED, UNSUPPORTED, DEFERRED, UNKNOWN. Operational lifecycle: UNINITIALIZED, INITIALIZING, READY, DEGRADED, STOPPING, STOPPED, FAILED. Acceptance verdict remains the separate normative vocabulary PASS, FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE or DEFERRED. These vocabularies MUST NOT be conflated.

## Transition rules
Transitions require an owning capability contract and evidence. UNKNOWN is not READY. UNSUPPORTED/DEFERRED capabilities cannot be silently invoked. READY requires dependency health, validated configuration and declared prerequisites. DEGRADED requires explicit reduced capability set and safe behavior. FAILED/STOPPED rejects new work. Shutdown prevents new admission and drains or classifies active operations within bounded policy.

## Ownership and consumers
Application coordinates lifecycle events. Each domain owns its component's internal lifecycle and health assertions. Presentation may read status but cannot mutate it. Composition root initializes and stops components in dependency order.

## Errors and concurrency
Reject illegal transitions, stale health reports and version mismatch. Serialize lifecycle changes per component; concurrent requests must observe a consistent immutable snapshot. No hidden global state or inferred readiness.

## Domain CAPs and contracts
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001. Contracts: CT-ENG-001 and the capability lifecycle/status contracts in 03-contracts.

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