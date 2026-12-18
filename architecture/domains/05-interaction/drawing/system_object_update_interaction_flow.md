# System Object Update Interaction Flow

**Specification ID:** INT-DRAW-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify the UI sequence for modifying one existing system-owned drawing object using an approved update proposal.

## Non-responsibilities
Does not define object semantics, decide whether the update is analytically justified, calculate new anchors, or determine ownership. 13-drawing owns reconciliation and 08-chart owns geometry.

## Owner / consumers
Owner: 05-interaction for UI update execution. Consumers: 13-drawing, 08-chart, 14-safety, 06-observation and 07-terminal.

## Preconditions
Object identity and SYSTEM_OWNED status must be proven. Current object state must match the proposal's expected version/fingerprint. New anchors/style/visibility must be valid for current chart geometry. Human confirmation is bound to the exact update.

## Inputs / outputs
Inputs: object identity, prior fingerprint, target properties, new anchors, chart generation, pre-action evidence and authorization. Outputs: update dispatch result plus fresh post-action evidence for reconciliation.

## Execution protocol
Revalidate target/chart; select exact object; verify selected identity and current fingerprint; revalidate authorization; update only declared properties; avoid changing unspecified properties; capture fresh evidence; verify each postcondition and reconcile with 13-drawing.

## Errors / uncertainty
Object missing/changed, ambiguous selection, stale anchors, focus loss, partial update, dialog mismatch or postcondition mismatch yields UNKNOWN/FAILED. No automatic revert unless a separate compensating action is defined and newly authorized.

## Security / privacy
Only system-owned objects may be changed. USER_OWNED and UNKNOWN objects are immutable. Never use update flow for orders, account controls or prohibited actions.

## State / concurrency
Serialize updates per object. Concurrent manual changes invalidate the fingerprint and approval. Do not overwrite newer object state.

## Lifecycle
Update authorization expires on chart/object generation change. Partial or unknown update enters recovery workflow and blocks further updates.

## Traceability
Constitution §§1–2, 5–10, 22–24, 31–34, 40–41. CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001, CAP-INT-002.

## Tests
Correct property update; unspecified properties preserved; wrong object selection; user-owned object denied; concurrent manual edit; anchor invalidation; partial update; timeout; post-capture mismatch; no blind revert.

## Acceptance
Requires real MT5 integration tests and independently verified ownership/postconditions. NOT PROVEN.

## Benchmark rubric
Compare typed update contracts with Pydantic and fault/negative testing with pytest. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
