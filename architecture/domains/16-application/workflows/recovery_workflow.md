# Application Recovery Workflow

- **Specification ID:** APP-WF-REC-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate safe application recovery after interruption, partial completion, dependency loss or restart, using each resource-owning domain's recovery contract.

## Non-responsibilities
Does not implement database backup, evidence reconciliation, process relaunch, window focus, UI action retry, or domain-specific state repair. Resource owners determine their recoverable state and evidence.

## Recovery inputs and sequence
Require startup/recovery ID, last durable checkpoint references, pending operation IDs, current configuration/schema versions, target identity observations and explicit cancellation/deadline. Load durable state through contracts; classify each pending operation as completed, not started, failed or UNKNOWN; reconcile database/evidence references; verify current MT5 process/window identity; invalidate stale screenshots, coordinates, approvals and chart geometry; request fresh observations before new work; surface unresolved cases for human review.

## Safety rules
Never replay a state-changing UI action after crash unless its idempotency and actual non-execution are proven by the owning contract. If action may have occurred, mark UNKNOWN and stop dependent work. Do not infer completion from an old screenshot or a checkpoint alone. Preserve user-owned and unknown drawing objects. Prohibited order actions remain unreachable.

## Output and lifecycle
Return a typed recovery report with operation IDs, recovered/blocked/unknown items, evidence references, resource status and required human decision. Recovery must be idempotent and bounded; repeated recovery cannot duplicate side effects. Shutdown and cancellation leave durable, inspectable state.

## Domain CAPs and contracts
CAP-OPS-001, CAP-DATA-001, CAP-INT-002, CAP-VAL-001. Contracts: CT-ENG-001, CT-DATA-001, CT-INT-003 and resource-owner recovery contracts.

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