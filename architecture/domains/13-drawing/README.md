# Drawing

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

## Responsibility
Own the semantics and lifecycle of system-managed chart drawings and analytical overlays, including stable identity, ownership evidence, anchors, styles, timeframe visibility, duplicate/clutter handling, monitoring, correction/removal proposals and visual postconditions.

## Includes
- Typed drawing-object identity and system ownership ledger.
- Time/price anchors bound to the current chart identity and geometry generation.
- Drawing styles, timeframe visibility and deterministic timeframe color policy.
- Create/update/monitor/correction/removal lifecycle specifications.
- Duplicate detection, clutter control, ownership reconciliation and audit evidence.
- Protection of user-owned, unknown or ambiguously identified objects.

## Excludes
- Native MT5 tool catalog, indicator catalog, parameter definitions and suitability; these belong to `12-analysis-tools`.
- Chart geometry, viewport and coordinate transforms; these belong to `08-chart`.
- Market interpretation and analytical rulebooks; these belong to `10-market-structure` and `11-intelligence`.
- UI execution and authorization; these belong to `05-interaction` and `14-safety`.

## Dependency rule
This domain consumes approved analysis proposals, current chart geometry and verified native-tool metadata through contracts. It owns drawing-object semantics and lifecycle, but it does not directly perform mouse/keyboard actions or bypass human confirmation.

## Traceability
CAP-DRAW-001 and the drawing/overlay portions of CAP-TOOLS-003 are its primary acceptance links. An object with ownership state `UNKNOWN` must never be changed or deleted.

This directory does not assert that any capability is implemented or accepted.
