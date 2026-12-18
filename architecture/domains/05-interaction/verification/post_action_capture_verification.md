# Post-Action Capture Verification

**Specification ID:** INT-VERIFY-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify acquisition and evaluation of a fresh visual capture after each state-changing UI action.

## Non-responsibilities
Does not implement the capture adapter, decide action authorization, or replace domain-specific reconciliation.

## Owner / consumers
Owner: 05-interaction for verification orchestration. Consumer: 06-observation for capture; 07-terminal/08-chart for identity; 13-drawing for object reconciliation; 14-safety for policy.

## Inputs / outputs
Inputs: action correlation, target identity/generation, expected postcondition, pre-action evidence reference, freshness window and deadline. Outputs: verified capture reference and SUCCESS/FAILURE/UNKNOWN verdict.

## Contract
The post-action frame must be newly acquired after dispatch, bound to the same current target and relevant chart identity, and carry timestamp/hash/geometry/display metadata. Pre-action evidence cannot prove post-action success. Freshness limits and image-quality thresholds are per-action approved values; do not invent them here.

## Failure behavior
Capture timeout, stale frame, target change, empty/corrupt image, focus loss, unexpected dialog or insufficient visual signal produces UNKNOWN/FAILURE and stops dependent operations. No retry or success inference based solely on input API return.

## Security / privacy
Capture only approved target surface and minimum region. No secure desktop bypass. Evidence retention and redaction are governed by 15-persistence and privacy policy.

## State / concurrency
Verification is bound to action correlation and target generation. A later manual user action may invalidate the comparison and require a new observation.

## Lifecycle
One fresh capture per state-changing action, plus bounded additional observation only if the action contract explicitly defines a settle window. No indefinite polling.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-INT-002 and CAP-OBS-002; CAP-OBS-001 is the target identity prerequisite.

## Tests
Pre-frame reuse denied; capture before dispatch denied as postcondition; valid fresh capture; delayed redraw; stale timestamp; target changed; corrupt frame; no visible change; wrong chart changed; focus theft; MT5 freeze; timeout; missing capture stops next action.

## Acceptance
Requires real Windows/MT5 evidence for all approved action types, including negative/fault cases. CAP-INT-002 remains NOT PROVEN until independently reviewed.

## Benchmark rubric
Compare image integrity handling with Pillow, lifecycle traces with OpenTelemetry Python and fault tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
