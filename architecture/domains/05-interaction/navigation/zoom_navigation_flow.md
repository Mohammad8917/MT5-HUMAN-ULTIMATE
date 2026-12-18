# Zoom Navigation Flow

**Specification ID:** INT-NAV-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify a bounded UI-only chart zoom-in/zoom-out operation and its postcondition verification.

## Non-responsibilities
Does not set an analytical zoom target, infer candle count, pan/scroll the chart, or change system display scaling.

## Owner / consumers
Owner: 05-interaction. Consumers: 08-chart for viewport/scale state, 07-terminal for target identity, 14-safety for authorization, 06-observation for fresh evidence.

## Inputs / outputs
Inputs: direction (in/out), bounded step count, chart target, viewport generation, pre-action capture and authorization. Outputs: dispatch status and newly observed scale/viewport state.

## Contract
Only the chart zoom controls/gestures approved for the exact target MT5 build are used. Step count is bounded and one logical operation per authorization. After zoom, capture fresh evidence and recompute chart geometry; old pixel mappings are invalid. Zoom does not alter symbol/timeframe identity.

## Errors / uncertainty
Wrong target, no visible scale change, unexpected window zoom, focus loss, chart redraw delay or uncertain input yields UNKNOWN/FAILED. No repeated zoom without observing current state.

## Security / privacy
Do not use keyboard shortcuts that may trigger order or unrelated terminal actions. Authorization is scoped to direction and bounded step count.

## State / concurrency
Serialize zoom per chart. Manual zoom invalidates expected state and pending coordinates.

## Lifecycle
Bounded steps, settle deadline, fresh capture and postcondition check. Cancellation after dispatch requires reconciliation.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 31–34, 40–41. CAP-INT-001, CAP-INT-002, CAP-CHART-002, CAP-OBS-002, CAP-OPS-001.

## Tests
Zoom in/out; min/max boundaries; exact step bound; manual zoom race; wrong chart; focus loss; key mapping per build; delayed redraw; coordinate invalidation; timeout after delivery.

## Acceptance
Requires actual MT5 build tests and measured zoom postconditions. NOT PROVEN.

## Benchmark rubric
Compare image/geometry evidence with Pillow and interaction testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
