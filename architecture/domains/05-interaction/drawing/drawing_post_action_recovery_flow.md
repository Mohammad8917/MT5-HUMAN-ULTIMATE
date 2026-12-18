# Drawing Post-Action Recovery Flow

**Specification ID:** INT-DRAW-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define safe recovery coordination when a visual drawing action may have partially executed, failed or produced an uncertain postcondition.

## Non-responsibilities
Does not own drawing-object semantics, decide object ownership, invent anchor corrections, or automatically delete/recreate an object. 13-drawing owns object identity/lifecycle; 08-chart owns geometry; 14-safety owns authorization.

## Owner / consumers
Owner: 05-interaction for execution recovery sequencing. Consumers: 13-drawing, 08-chart, 06-observation, 14-safety and 07-terminal through contracts.

## Inputs / outputs
Inputs: action correlation, expected object postcondition, pre-action evidence, dispatch status, fresh capture, target/chart generation and drawing ownership state. Outputs: VERIFIED, SAFE_TO_RETRY_PROPOSAL, MANUAL_REVIEW_REQUIRED, FAILED or UNKNOWN.

## Recovery sequence
Stop dependent actions; retain the action and pre-action evidence; capture fresh target-bound visual evidence; verify target and chart identity; compare observed object state with expected postcondition; request 13-drawing reconciliation; preserve user/unknown objects; request new authorization before any corrective action. No automatic delete/recreate.

## Errors / uncertainty
Missing capture, ambiguous object identity, unknown ownership, stale geometry, modal dialog or mismatch yields MANUAL_REVIEW_REQUIRED/UNKNOWN. Recovery cannot convert an uncertain state into success.

## Security / privacy
No recovery path may bypass human confirmation or prohibited-action policy. Preserve minimal evidence and redact sensitive screen data.

## State / concurrency
Recovery is serialized per chart/object correlation. Manual user edits invalidate stale recovery proposals. Object ownership remains authoritative in 13-drawing.

## Lifecycle
Recovery has a bounded deadline and terminal status. Unresolved recovery is persisted/reported through approved contracts and must not loop indefinitely.

## Traceability
Constitution §§1–2, 5–10, 22–24, 31–34, 40–41. CAP-INT-002 and CAP-DRAW-001; related CAP-TOOLS-003, CAP-OBS-002, CAP-OPS-001.

## Tests
Partial drawing; no visible change; duplicate object; wrong chart; stale coordinates; user edits between capture and recovery; unknown ownership; capture failure; timeout after possible dispatch; corrective action requires new approval; no blind retry.

## Acceptance
Requires fault-injected MT5 UI tests and independent drawing ownership verification. NOT PROVEN.

## Benchmark rubric
Compare explicit recovery state contracts with Pydantic/FastAPI and fault-injection strategy with pytest; no ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
