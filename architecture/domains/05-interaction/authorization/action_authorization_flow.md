# Action Authorization Flow

**Specification ID:** INT-AUTH-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify the sequence and data required to authorize one proposed visual UI action before it reaches the input adapter.

## Non-responsibilities
Does not define safety policy or decide which action is allowed; 14-safety owns the authorization decision. Does not dispatch input, infer user consent, or verify postconditions.

## Owner / consumers
Owner: 05-interaction for orchestration of the authorization handoff. Consumers: 14-safety policy boundary, 04-platform input adapter, 07-terminal target identity, 08-chart geometry and 06-observation evidence.

## Dependencies
Allowed: typed action proposal, target identity, current chart/viewport generation, authorization decision and human-approval reference. Forbidden: direct imports of safety internals, untyped command strings, raw keyboard/mouse sequences from analysis, or bypass around 14-safety.

## Inputs / outputs
Inputs: action type and parameters, intended target, precondition evidence, expiry/deadline, risk class and required confirmation level. Outputs: authorized action envelope or explicit DENY/EXPIRED/UNKNOWN result with correlation ID.

## Required flow
1. Validate schema and action identifier.
2. Resolve and verify target identity/generation.
3. Validate evidence freshness and relevant chart/viewport generation.
4. Ask 14-safety for policy decision; default deny on missing/error.
5. Obtain explicit human confirmation when required, bound to exact action and target.
6. Revalidate target, geometry, authorization expiry and preconditions immediately before dispatch.
7. Dispatch exactly one bounded action.
8. Route result to fresh-capture verification; no downstream action before verified outcome.

## Errors / uncertainty
Unknown action, missing target, stale evidence, policy timeout, denied confirmation, expired approval, target change and dispatch uncertainty are distinct terminal results. No fallback authorization.

## Security / privacy
Approval must be non-replayable, scoped to action/parameters/target and short-lived according to approved policy. Do not log secrets or raw sensitive screen contents. Caller identity is authenticated within the process boundary.

## State / concurrency
Authorization envelopes are immutable snapshots. Concurrent requests cannot reuse approval tokens or race target revalidation. A single action correlation ID binds proposal, approval, dispatch and verification.

## Lifecycle
Authorization expires at deadline or any material target/precondition change. Cancellation before dispatch prevents dispatch; cancellation after possible delivery requires reconciliation.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. Primary CAP-INT-001; postcondition handoff to CAP-INT-002; related CAP-OBS-001/002 and CAP-OPS-001.

## Tests
Default deny; allowed action; forbidden order action; unknown action; stale target; viewport change; expired/replayed token; parameter tampering; policy service failure; approval bound to wrong target; race between validation and dispatch; timeout after possible delivery.

## Acceptance
Requires safety-policy contract tests and real Windows/MT5 integration evidence. This flow alone cannot satisfy CAP-INT-001. NOT PROVEN.

## Benchmark rubric
Compare typed boundary design with Pydantic/FastAPI; contract and adversarial tests with pytest; trace correlation with OpenTelemetry Python. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
