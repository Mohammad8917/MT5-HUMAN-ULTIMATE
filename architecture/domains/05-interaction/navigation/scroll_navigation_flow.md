# Scroll Navigation Flow

**Specification ID:** INT-NAV-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify a bounded, authorized UI workflow for scrolling the visible MT5 chart/viewport.

## Non-responsibilities
Does not infer market meaning, calculate chart coordinates, change timeframe/symbol, or use scroll to interact with order panels or unrelated windows.

## Owner / consumers
Owner: 05-interaction. Consumers: 08-chart for viewport state, 07-terminal for target identity, 14-safety for authorization, 06-observation for fresh evidence.

## Inputs / outputs
Inputs: scroll direction/amount within an approved bound, chart region, target identity, viewport generation, pre-action capture and authorization. Outputs: dispatch result and fresh viewport observation.

## Contract
Scroll target must be the verified chart region, not an arbitrary window. Amount and direction are typed and bounded; no unbounded scroll-to-end. Capture before/after; update viewport generation only after observation confirms the change. Coordinate mappings tied to the previous viewport are invalidated.

## Errors / uncertainty
Focus mismatch, pointer outside chart, modal dialog, unexpected panel scroll, timeout or no visible change is failure/unknown. No blind repeat.

## Security / privacy
No scroll interaction with account/order panels or privileged dialogs. Authorization is scoped to the chart and exact direction/amount.

## State / concurrency
Serialize navigation per chart. Manual scroll during the operation invalidates the expected state and requires reconciliation.

## Lifecycle
Single scroll command, bounded settle condition, fresh capture, postcondition check. Cancellation after dispatch may leave viewport changed; record UNKNOWN until observed.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 31–34, 40–41. CAP-INT-001, CAP-INT-002, CAP-CHART-002, CAP-OBS-002, CAP-OPS-001.

## Tests
Scroll inside/outside chart; both directions; maximum bounds; wrong window; manual concurrent scroll; stale viewport; modal dialog; no-op; delayed redraw; timeout after delivery; capture unavailable.

## Acceptance
Requires actual MT5 viewport tests and proof that coordinate mappings invalidate correctly. NOT PROVEN.

## Benchmark rubric
Compare geometry evidence with Pillow and contract/fault tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
