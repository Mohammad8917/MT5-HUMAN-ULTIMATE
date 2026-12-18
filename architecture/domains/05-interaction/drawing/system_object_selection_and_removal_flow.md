# System Object Selection and Removal Flow

**Specification ID:** INT-DRAW-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify how an existing system-owned drawing object is selected and, when explicitly authorized, removed through the MT5 UI.

## Non-responsibilities
Does not establish ownership, decide invalidity, or select objects based on visual similarity. 13-drawing owns stable object identity and ownership proof; 14-safety owns authorization.

## Owner / consumers
Owner: 05-interaction for UI selection/removal mechanics. Consumers: 13-drawing, 08-chart, 14-safety, 06-observation and 07-terminal.

## Preconditions
The object must have a stable system identity linked to current chart identity, a verified ownership state of SYSTEM_OWNED, a valid reason for removal, fresh visual evidence and an explicit human-approved removal action. USER_OWNED or UNKNOWN ownership is immutable and cannot be selected for destructive modification/removal.

## Inputs / outputs
Inputs: object identity, expected type/anchors, ownership evidence, chart/window generation, removal reason, pre-action capture and authorization. Outputs: selection/removal dispatch result and fresh verification evidence.

## Execution protocol
Revalidate target and chart; select the object using the approved UI mechanism; verify selected object identity and handles/anchors; revalidate authorization; perform one remove action; capture fresh evidence; reconcile disappearance with 13-drawing. If selection is ambiguous, stop without deletion.

## Errors / uncertainty
Multiple matching objects, object changed by user, selection not visible, wrong chart, ownership mismatch, timeout or missing post-capture yields UNKNOWN/MANUAL_REVIEW. No delete-all or bulk removal.

## Security / privacy
Destructive actions require explicit confirmation scoped to the exact object. Never remove user or unknown objects. Order/account controls remain prohibited.

## State / concurrency
Serialize per chart/object. Manual edits invalidate selection and authorization. Object IDs are not reused across chart generations without reconciliation.

## Lifecycle
Selection state is ephemeral. On cancellation/focus loss, clear selection only if safe and verify; otherwise mark state unknown. Removal attempt is terminally reconciled before another action.

## Traceability
Constitution §§1–2, 5–10, 22–24, 31–34, 40–41. CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001, CAP-INT-002.

## Tests
System-owned object removal; user-owned object protected; unknown ownership protected; duplicate visual match; object changes between approval and delete; selection mismatch; focus loss; stale chart; delete timeout; post-capture missing; no bulk delete.

## Acceptance
Requires ownership proof and real MT5 tests demonstrating zero unauthorized user-object deletion. NOT PROVEN.

## Benchmark rubric
Compare validation/authorization contracts with Pydantic and destructive-action test discipline with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
