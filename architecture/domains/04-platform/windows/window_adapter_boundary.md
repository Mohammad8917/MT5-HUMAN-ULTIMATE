# Windows Window Adapter Boundary

**Specification ID:** PLAT-WIN-006  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Expose read-only window enumeration and narrowly scoped window metadata/focus operations through typed Windows platform contracts.

## Non-responsibilities
Does not determine which window is the authorized MT5 terminal, interpret chart content, authorize actions, send keyboard/mouse input, or change terminal settings.

## Owner / consumers
Owner: 04-platform. Consumer: 07-terminal for terminal-specific identity and 05-interaction for window targeting/focus through approved contracts. Safety authorization remains in 14-safety.

## Allowed / forbidden dependencies
Allowed: documented Windows window APIs behind adapter boundary; 03-contracts window metadata and operation result types. Forbidden: title-only identity; direct imports into analysis/drawing domains; arbitrary HWND from untrusted input; hidden-window control; order-entry or terminal business logic.

## Inputs / outputs
Inputs: session capability, optional constrained window query, expected process identity reference and approved focus request. Outputs: immutable window snapshot with HWND, PID association, title, bounds, visibility/minimized state, owning session and query timestamp; focus operation result is not proof of keyboard delivery.

## Contract
HWND is ephemeral and may be reused; pair it with process creation identity and revalidate before each state-changing operation. Title text is diagnostic and may change; it is not sufficient identity. Bounds include coordinate space and display generation. Focus requests report OS result and uncertainty without claiming the target received input.

## Errors / uncertainty
Window destroyed/recreated, handle reuse, access denied, ambiguous process association, session change, focus denial and stale bounds are explicit. Any identity uncertainty fails closed.

## Security / privacy
No foreground stealing or focus bypass outside the approved interaction policy. Do not control secure/system windows. Redact user-specific window titles where needed.

## State / concurrency
Window snapshots are immutable and short-lived. Handle operations are serialized where required. Revalidate process/window association after asynchronous delays.

## Lifecycle
No long-lived unvalidated HWND cache. Notifications and handles are released on shutdown. Focus state is re-observed before dependent input.

## Traceability
Constitution §§2, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-001, CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
HWND reuse; PID reuse; title collision; multiple MT5 windows; minimized/hidden window; focus denial; session switch; window movement/resize; stale bounds; destroyed target; unauthorized HWND; no input side effect.

## Acceptance
Requires real Windows integration evidence and independent terminal identity/authorization tests. This adapter alone cannot satisfy CAP-OBS-001 or CAP-INT-001. NOT PROVEN.

## Benchmark rubric
Compare window/platform isolation with CPython abstractions and test patterns with pytest. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
