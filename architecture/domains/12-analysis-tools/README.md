# Analysis Tools

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

## Responsibility
Own the actual-build inventory and versioned catalog of native MT5 drawing/analysis tools and indicators; typed tool/indicator metadata; parameter definitions and constraints; availability dispositions; suitability rules; and minimum-sufficient tool selection.

## Includes
- Native drawing-tool and indicator discovery from the supported installed MT5 build.
- Stable catalog identifiers, localized UI labels, menu paths, build/version provenance and compatibility deltas.
- Indicator identity, parameters, defaults, valid ranges, dependencies and observable rendering constraints.
- Suitability, capability/limitation metadata and evidence-based selection/abstention.
- Evidence-backed disposition for Volume, tick volume versus real volume, Volume Profile and VWAP.

## Excludes
- Drawing-object identity, ownership ledger, anchors, style lifecycle, overlay creation/edit/removal and user-object protection; these belong to `13-drawing`.
- Chart identity, viewport, scale and coordinate transforms; these belong to `08-chart`.
- Market-structure interpretation and MTF/confluence semantics; these belong to `10-market-structure` and `11-intelligence`.
- Mouse/keyboard execution, authorization and post-action verification; these belong to `05-interaction` and `14-safety`.

## Dependency rule
This domain publishes verified catalog and suitability contracts. It must not import another domain's internal implementation or create circular dependencies. It does not directly create, modify or delete chart objects.

## Traceability
CAP-TOOLS-001, CAP-TOOLS-002, CAP-IND-001 and CAP-ANALYTICS-001 are its primary acceptance links. No tool is considered supported without actual-build evidence and its required acceptance verdict.

This directory does not assert that any capability is implemented or accepted.
