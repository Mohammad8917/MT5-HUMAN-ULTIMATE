# Native Object Creation Interaction Flow

**Specification ID:** INT-DRAW-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify the bounded UI interaction sequence for creating one approved native MT5 drawing object from an already validated drawing proposal.

## Non-responsibilities
Does not choose the drawing tool, calculate market meaning, generate anchors, define object identity/ownership, or verify semantic correctness. 12-analysis-tools owns catalog/suitability; 13-drawing owns object semantics; 08-chart owns geometry.

## Owner / consumers
Owner: 05-interaction for UI execution. Consumers: 12-analysis-tools, 13-drawing, 08-chart, 14-safety, 06-observation and 07-terminal through approved contracts.

## Dependencies
Allowed: verified native tool descriptor, typed anchor proposal, current chart geometry, authorized action envelope, target identity and capture contracts. Forbidden: guessed menu coordinates/tool names; direct market-structure inference; arbitrary click macros; unverified custom indicators/scripts/EAs.

## Inputs / outputs
Inputs: exact tool identity/version, anchor sequence, style/visibility parameters, chart generation, pre-action evidence and human authorization. Outputs: dispatch result and action correlation; actual object existence is established only by fresh verification and drawing reconciliation.

## Execution protocol
Verify terminal/window/chart identity; verify geometry and anchor validity; check no duplicate and object-count/clutter constraints through 13-drawing; confirm tool availability from 12-analysis-tools; obtain scoped approval; execute one UI interaction sequence limited to the approved creation gesture; stop on unexpected menu/dialog/focus change; capture fresh evidence; verify object presence, type, anchors and style; return evidence to 13-drawing.

## Errors / uncertainty
Tool missing, menu mismatch, click ambiguity, focus loss, partial anchor entry, dialog interference, timeout or mismatched object is FAILED/UNKNOWN. Never repeat the creation gesture blindly; duplicates are possible.

## Security / privacy
Only approved native tools from the actual target build. No scripts, EAs, custom EX5 or external feeds without separately approved scope change. No order entry.

## State / concurrency
Serialize creation per chart. Any manual chart change or viewport generation change invalidates anchor coordinates and authorization.

## Lifecycle
One proposal/action correlation per object creation. Cancellation stops further inputs; if some inputs may have landed, route to drawing recovery rather than assume rollback.

## Traceability
Constitution §§2, 5–10, 22–24, 31–34, 40–41. CAP-TOOLS-003, CAP-DRAW-001, CAP-INT-001 and CAP-INT-002; related CAP-OBS-001/002.

## Tests
Tool absent; wrong menu; anchor order; partial click sequence; focus theft; stale geometry; duplicate; manual interference; wrong object type; wrong anchors; timeout after possible creation; fresh screenshot required; no retry without new approval.

## Acceptance
Requires actual MT5 build tests for each cataloged object class and independent drawing reconciliation. NOT PROVEN.

## Benchmark rubric
Compare explicit interaction contracts with Pydantic/FastAPI and test fault coverage with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
