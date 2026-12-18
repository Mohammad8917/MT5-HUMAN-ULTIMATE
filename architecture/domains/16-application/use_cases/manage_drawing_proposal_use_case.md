# Manage Drawing Proposal Use Case

- **Specification ID:** APP-UC-DRAW-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate creation, review, persistence and handoff of a descriptive drawing proposal produced by drawing/analysis domains. A proposal is not an instruction to execute and is not authorization.

## Non-responsibilities
Does not infer chart geometry, choose native tools, draw/edit/delete chart objects, determine object ownership, authorize actions, or implement MT5 interaction. Drawing owns proposal semantics and object lifecycle; safety and interaction own authorization/execution.

## Preconditions and input
Typed request includes operation ID, current chart identity, fresh observation/evidence references, requested drawing intent, proposal/rule version, expiry and cancellation/deadline. Validate evidence provenance and chart geometry context. Reject stale or cross-chart references.

## Workflow and output
Invoke drawing-owned proposal contract; preserve tool selection rationale, parameters, anchors, timeframe visibility, confidence, uncertainty, invalidation and expiry; persist proposal and evidence references through repository contracts; return immutable proposal ID/status and required human review. Before any separate visual application, require ownership checks, approved action allowlist, explicit human confirmation, and post-action verification. Unknown/user-owned objects are protected.

## Failure
Missing/stale evidence, unknown ownership, unsupported tool, invalid geometry, persistence failure, approval denial or uncertain postcondition yields explicit rejection/abstention/UNKNOWN. No automatic draw or delete retry.

## Domain CAPs and contracts
CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001, CAP-INT-002, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. Contracts: CT-DRAW-001, CT-TOOLS-001/002/003, CT-CHART-001/002, CT-INT-001/002/003 and CT-DATA-001.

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