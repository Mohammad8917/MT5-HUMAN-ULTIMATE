# Window Identity

**Specification ID:** TERM-ID-006  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define identity and continuity semantics for the specific top-level MT5 window bound to a verified terminal process instance.

## Non-responsibilities
Does not enumerate windows or call Win32 APIs, set focus, restore/minimize windows, capture pixels, interpret chart content or execute mouse/keyboard input.

## Owner and boundary
07-terminal owns semantic window identity. 04-platform owns HWND discovery, window metadata, geometry and OS adapter behavior. Consumers: 06-observation capture, 05-interaction target selection, 08-chart and 16-application. Allowed dependencies: public 03-contracts and 04-platform window metadata port. Forbidden: direct OS APIs, OCR internals, broker APIs, MT5 Python API, MQL5 bridge and UI action execution.

## Contract
WindowIdentity contains opaque window ID, native handle reference (platform-scoped, not globally stable), owning process identity reference, terminal generation, window role, observed title as untrusted display metadata, visibility/minimized/foreground state, geometry/display generation, observation timestamp, adapter provenance and status.

A handle value alone is not identity. The binding requires owner-process identity and generation. Child dialogs, splash screens, tooltips and unrelated windows must be distinguished from the intended main terminal window.

## Invariants
- HWND reuse after destruction creates a new window identity.
- A window must be proven to belong to the selected process instance.
- A title match cannot override owner-process mismatch.
- Foreground/focus state is dynamic metadata, not part of stable identity.
- Geometry changes invalidate geometry-dependent mappings but do not necessarily change terminal identity.
- Missing, ambiguous or stale ownership evidence blocks capture/action targeting.
- This contract does not authorize focus or input.

## Errors and uncertainty
Handle invalid/reused, owner PID mismatch, process exited, multiple main windows, child-window confusion, inaccessible metadata, geometry unavailable and display-generation mismatch are explicit. Never fall back to an arbitrary visible window.

## Security and privacy
Do not expose raw handles in user-facing logs. Validate all adapter values. Window identity cannot be used as an authorization token.

## State and concurrency
Immutable observation with separate geometry/focus snapshots. Revalidate handle-owner binding immediately before capture/action boundary. Concurrent window changes produce a new observation generation.

## Traceability
CAP-OBS-001 primary; CAP-OBS-002 dependent capture; CAP-INT-001 interaction authorization/target allowlist; CAP-INT-002 post-action verification; CAP-OPS-001; CAP-VAL-001. Contracts CT-WIN-001 and CT-WIN-002. Exact 41-section IDs must be resolved centrally.

## Tests and acceptance
Test main vs child windows, same title/different process, HWND reuse, process exit, multiple terminals, focus theft, minimized/restored, move/resize, display/DPI change and stale handle rejection. Actual Windows/MT5 target evidence is mandatory. Acceptance NOT PROVEN.

## Benchmark rubric
Compare identity and state modeling with Pydantic/CPython, boundary tests with pytest and trace correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.