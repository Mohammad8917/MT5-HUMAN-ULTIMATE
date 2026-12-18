# Timeframe Navigation Flow

**Specification ID:** INT-NAV-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify the UI-only workflow for changing a chart timeframe and verifying the active timeframe.

## Non-responsibilities
Does not select a timeframe for trading purposes, infer market regime, alter symbol, or use APIs to query hidden candle data.

## Owner / consumers
Owner: 05-interaction. Consumers: 08-chart for timeframe/viewport state, 07-terminal for target identity, 14-safety for authorization and 06-observation for evidence.

## Inputs / outputs
Inputs: exact requested timeframe identifier, supported UI catalog entry, chart identity, pre-action evidence and authorization. Outputs: dispatch result and fresh observed timeframe/viewport.

## Contract
Timeframe identifiers map to explicit visible MT5 controls for the tested build. Unknown or unsupported timeframe is denied. After selection, capture fresh evidence and verify exact timeframe, chart identity and updated viewport generation. All timeframe-dependent coordinate mappings and analysis snapshots become stale until refreshed.

## Errors / uncertainty
Unknown timeframe mapping, menu mismatch, no visible change, delayed redraw, wrong chart, manual intervention or timeout yields UNKNOWN/FAILED. No fallback to a nearby timeframe.

## Security / privacy
No order/account controls. Exact action is human-confirmed when policy requires; no implied approval from prior navigation.

## State / concurrency
Serialize per chart. Concurrent symbol/timeframe changes conflict and must be rejected or sequenced by the application workflow with fresh validation.

## Lifecycle
Single timeframe action; bounded settle; fresh capture; postcondition. Cancellation after possible delivery requires reconciliation.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 31–34, 40–41. CAP-INT-001, CAP-INT-002, CAP-CHART-001, CAP-CHART-002, CAP-OBS-002, CAP-OPS-001.

## Tests
Every approved timeframe mapping; unsupported value; chart identity mismatch; delayed redraw; same timeframe no-op; wrong chart; manual race; stale geometry invalidation; timeout; fresh capture required.

## Acceptance
Requires target-build evidence for each timeframe mapping and invalidation behavior. NOT PROVEN.

## Benchmark rubric
Compare typed identifiers with Pydantic and test matrix design with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
