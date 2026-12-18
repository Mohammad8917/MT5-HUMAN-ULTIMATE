# Human Approval Workflow

- **Specification ID:** APP-WF-AUTH-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate obtaining, binding, validating, expiring and recording explicit human approval for one permitted sensitive visual UI action. Safety owns authorization policy; interaction owns execution and verification.

## Non-responsibilities
Does not decide the allowlist, infer consent from silence, generate trading decisions, execute UI input, or override denial. A proposal is not approval.

## Ownership and binding
Application owns sequence; safety validates policy; presentation shows exact request; interaction enforces execution gates; persistence records audit. Approval binds unique approval/operation IDs, exact allowlisted action, target process/window/chart identity, exact parameters and affected region/object, evidence/proposal references and freshness, purpose, expected visible postcondition, expiry and requester version. Any change invalidates approval.

## State and workflow
States: NOT_REQUESTED → PENDING → APPROVED | DENIED | EXPIRED | REVOKED | INVALIDATED. Only a current, unexpired, matching APPROVED decision may proceed. Timeout/no response is not consent. Validate action and target; obtain safety decision; present all material parameters; capture explicit human response; revalidate scope/expiry/evidence immediately before execution; pass approval reference to interaction for independent enforcement; require fresh post-action observation; persist request, decision and outcome.

## Failure and security
Deny buy/sell/close/modify/new_order/one_click and aliases, account/position changes and unknown actions regardless of approval. No stale, replayed, forged, cross-target or parameter-mismatched approval. Safety unavailable, unknown identity, stale evidence, clock uncertainty, presentation/persistence failure or postcondition UNKNOWN stops dependent execution. No automatic retry if UI input may have occurred. Approval references are scoped, non-replayable and revocable; audit data is protected and redacted.

## Domain CAPs and contracts
CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-DATA-001, CAP-VAL-001. Contracts: CT-INT-001, CT-INT-002, CT-INT-003, CT-DATA-001 and safety-owned authorization contracts.

## Mandatory architectural invariants
- Application coordinates contracts; it never duplicates domain logic or imports another domain's private implementation.
- No MT5 Python API, MQL5 bridge, broker API, external market data, hidden tick/depth/history source, or order execution.
- automated_order_execution=false and human_confirmation_required=true remain immutable safety invariants.
- No buy/sell/close/modify/new_order/one_click action or alias is permitted. No trading recommendation.
- Unknown identity, stale evidence, failed authorization or unverified outcome stops dependent work. No silent success or speculative retry.
- All requests have explicit identity, correlation, deadline/cancellation and typed outcome. All resources have explicit owners and bounded lifecycle.
- No global mutable workflow state; immutable snapshots and request-scoped state only. Do not rely on the GIL for correctness.
- Sensitive screenshots/OCR/window data are minimized, access-controlled, redacted and retained only under approved policy.

## Traceability
- **41-item requirements:** Sections 17, 24 and 27 as applicable; Section 25 for persisted evidence/time; Section 35 for product boundaries; detailed Level 4 requirements remain governed by the advanced acceptance standard.
- **CAPs:** use only the verified identifiers listed below; CAP-OPS-001 and CAP-VAL-001 apply cross-cutting where lifecycle/independent evidence is relevant.
- **Contracts:** 03-contracts published typed request/result/event contracts, plus named domain contracts below. No new CT identifier is created by this specification.

## Required verification
Architecture import-direction and cycle checks; typed contract tests; negative and fault tests; cancellation/deadline and shutdown tests; unknown outcome handling; privacy/redaction checks; safety-denial tests; real adapter integration for any runtime claim.

## Acceptance evidence
Require exact commit, contract/schema versions, configuration, target environment, reproducible test commands and outputs, fault transcripts, evidence hashes and independent review. Mock-only evidence cannot prove target-runtime behavior.

## Benchmark rubric
Use relevant practices from Django, FastAPI, Pydantic, SQLAlchemy, pytest, CPython and OpenTelemetry Python only where applicable. These are review references, not a global ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.