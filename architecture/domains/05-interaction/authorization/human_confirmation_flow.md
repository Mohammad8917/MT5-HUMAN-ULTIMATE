# Human Confirmation Flow

**Specification ID:** INT-AUTH-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify how an explicit human decision is requested, bound to a proposed visual action, recorded and returned to the authorization workflow.

## Non-responsibilities
Does not decide whether confirmation is required, authorize prohibited actions, or treat a UI click/keypress as valid approval without binding to the proposal.

## Owner / consumers
Owner: 05-interaction for confirmation handoff and result correlation. 14-safety owns confirmation requirements and policy; 17-presentation owns confirmation UI.

## Allowed / forbidden dependencies
Allowed: typed confirmation request/result contracts; proposal identity and safety policy result. Forbidden: direct presentation implementation; implicit consent from silence, timeout, prior approval or default button; confirmation of order actions.

## Inputs / outputs
Inputs: exact action summary, parameters, target identity, consequences, evidence context, expiry and confirmation requirement. Outputs: APPROVED, REJECTED, CANCELLED, EXPIRED or UNKNOWN tied to the same immutable proposal.

## Contract
The user must see a clear description of the one action, intended target and material parameters. Approval is explicit and affirmative; no response means no authorization. Any proposal/target/parameter change invalidates the response. The confirmation UI must not present prohibited trading actions as selectable choices.

## Errors / uncertainty
UI unavailable, user session lost, duplicate response, malformed result, expired request or proposal mismatch blocks dispatch. Never infer approval from a closed dialog or default focus.

## Security / privacy
Prevent clickjacking, stale-dialog replay and approval confusion. Sensitive chart/account data is minimized. Approval record stores reference/hash and decision metadata, not unnecessary screenshot content.

## State / concurrency
Confirmation request is immutable and single-use. Concurrent dialogs cannot cross-bind responses. Correlation IDs bind user response to exact proposal.

## Lifecycle
Request expires at the approved deadline. Cancellation or app shutdown invalidates pending requests. Approval does not survive target/session change or policy-version change.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-INT-001 primary; CAP-OPS-001 lifecycle; CAP-VAL-001 independent evidence.

## Tests
No response; reject; approve; timeout; duplicate click; stale dialog; changed parameters; wrong target; user session switch; app shutdown; malicious/ambiguous action description; prohibited order action never offered.

## Acceptance
Requires usability/security review, correlation integrity tests and actual end-to-end approval-to-dispatch evidence. NOT PROVEN.

## Benchmark rubric
Compare typed request/response validation with Pydantic/FastAPI and interaction testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
