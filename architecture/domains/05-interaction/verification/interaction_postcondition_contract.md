# Interaction Postcondition Contract

**Specification ID:** INT-VERIFY-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the typed contract that every state-changing visual interaction must supply before dispatch and satisfy after fresh observation.

## Non-responsibilities
Does not perform capture, decide semantic chart correctness, authorize actions, or define drawing-object identity. 06-observation supplies evidence; 14-safety authorizes; 13-drawing/08-chart own semantic postconditions.

## Owner / consumers
Owner: 05-interaction for requiring and evaluating the interaction-level postcondition contract. Consumers: all visual action producers, 06-observation, 07-terminal, 08-chart, 13-drawing, 14-safety and 16-application.

## Inputs / outputs
Inputs: action ID, target identity/generation, precondition, expected observable state, tolerance/timeout policy, evidence freshness requirement and correlation ID. Outputs: SUCCESS, FAILURE or UNKNOWN with observed evidence and mismatch reasons.

## Contract fields
Every action defines: target; action fingerprint; relevant chart/window generation; pre-action evidence; expected state transition; observation method; acceptable tolerance; deadline; failure/unknown criteria; and evidence lineage. The postcondition must be observable and independently checkable, not merely “OS call returned success”.

## Verification semantics
SUCCESS requires a fresh capture from the same verified target and a match to the declared expected state. FAILURE means evidence proves the expected state was not reached or an invalid state occurred. UNKNOWN means evidence is absent, stale, contradictory or insufficient. UNKNOWN is never coerced to SUCCESS.

## Errors / uncertainty
Missing contract, invalid tolerance, stale evidence, mismatched generation, OCR ambiguity or capture failure prevents success.

## Security / privacy
Postcondition payloads are schema-validated and bounded. Do not persist raw sensitive content in generic diagnostics. Evidence access follows privacy policy.

## State / concurrency
Postcondition contract is immutable and bound to a single action correlation. Manual intervention or target change invalidates the expected state.

## Lifecycle
Created before authorization/dispatch; consumed once after the action; retained with outcome/evidence reference. Retry requires a new contract and approval.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-INT-002 primary; CAP-INT-001 prerequisite; CAP-OBS-002 evidence.

## Tests
Missing/weak postcondition; stale pre-frame reused; wrong target; expected state visible; mismatch; ambiguous OCR; capture unavailable; generation changed; timeout; prove UNKNOWN blocks dependent action.

## Acceptance
Requires contract tests and real target verification evidence for every supported action class. NOT PROVEN.

## Benchmark rubric
Compare schema/contract rigor with Pydantic and contract testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
