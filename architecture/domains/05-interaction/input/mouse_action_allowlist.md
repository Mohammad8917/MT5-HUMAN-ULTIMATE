# Mouse Action Allowlist

**Specification ID:** INT-INPUT-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the closed set and validation rules for mouse events used in approved visual navigation, selection and native drawing workflows.

## Non-responsibilities
Does not authorize actions, calculate screen coordinates, determine object ownership, or expose arbitrary pointer automation.

## Owner / consumers
Owner: 05-interaction. Consumers: 14-safety for authorization; 04-platform input adapter for transport; 08-chart for current geometry; 13-drawing for object semantics.

## Allowed / forbidden dependencies
Allowed: semantic mouse action identifiers, typed coordinates with declared coordinate space, target generation and authorization. Forbidden: raw unconstrained screen coordinates; click-anywhere API; hidden-window input; drag macros; order-button targeting.

## Inputs / outputs
Inputs: action ID, target window/chart, coordinate or anchor reference, button/gesture, duration/deadline and authorization. Outputs: one bounded mouse event/gesture result and correlation metadata.

## Allowlist requirements
Closed, versioned and evidence-backed. Entries may include move, single click, double click, bounded drag and release only when required by an approved navigation/drawing workflow. Each entry defines precondition, coordinate space, bounds, target, expected postcondition and timeout. Coordinates must be generated from current 08-chart geometry and invalidated on zoom/scroll/resize/DPI/symbol/timeframe change as applicable.

## Explicit prohibitions
No click on buy/sell/close/modify/new-order/one-click controls; no trade-ticket confirmation; no arbitrary UI region selection; no bulk delete; no unbounded drag; no click-through hidden or obscured windows. Ambiguous screen region is denied.

## Errors / uncertainty
Out-of-bounds coordinate, stale geometry, wrong target, focus loss, occlusion, modal dialog or uncertain event delivery blocks execution.

## Security / privacy
Reject caller-controlled raw coordinates unless validated against the exact approved chart/window bounds. No secure-desktop bypass or arbitrary screen control.

## State / concurrency
Serialize mouse operations per desktop. Button-down must have safe release semantics; gestures cannot interleave with other inputs.

## Lifecycle
One authorized gesture per operation. Cancellation releases button state where safe; uncertain delivery routes to post-action reconciliation.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 31–34, 40–41. CAP-INT-001, CAP-INT-002; related CAP-CHART-002, CAP-DRAW-001, CAP-TOOLS-003, CAP-OPS-001.

## Tests
Bounds; coordinate-space mismatch; stale generation; DPI/zoom/scroll changes; wrong target; order button target denied; user-owned object protected; drag cancellation; button-up cleanup; occlusion; timeout; duplicate click; manual interference.

## Acceptance
Requires per-gesture evidence on actual MT5 build and independent safety review. NOT PROVEN.

## Benchmark rubric
Compare coordinate/image handling with Pillow and schema validation with Pydantic; negative tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
