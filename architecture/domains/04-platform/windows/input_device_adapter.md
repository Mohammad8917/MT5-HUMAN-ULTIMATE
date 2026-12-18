# Windows Input Device Adapter

**Specification ID:** PLAT-WIN-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Provide a narrowly scoped low-level adapter for approved mouse/keyboard input events after authorization has already been granted by the safety/interaction layers.

## Non-responsibilities
Does not authorize actions, interpret chart state, choose tools, create trading commands, or expose a general-purpose macro/automation API.

## Owner / consumers
Owner: 04-platform for OS input transport. Primary consumer: 05-interaction through an explicit allowlisted input contract. 14-safety owns authorization and prohibited-action denial.

## Allowed / forbidden dependencies
Allowed: 03-contracts approved input event types and documented Windows input APIs. Forbidden: direct calls from analysis/drawing domains; arbitrary key sequences; unrestricted text injection; hidden window targeting; MT5 order-entry shortcuts; shell or scripting execution.

## Inputs / outputs
Inputs: already-authorized single input event, verified target/session identity, deadline and cancellation token. Outputs: transport result and OS-level diagnostic only; not proof that the intended UI postcondition occurred.

## Contract
Accept only a narrow allowlist of primitive navigation/selection events explicitly approved by the Interaction policy. The project-specific allowed actions include switch symbol/timeframe, zoom and scroll. Order-related actions (buy, sell, close, modify, new order, one-click or equivalents) are structurally absent and must be denied before this adapter. One action per call; no macro chains. Return accepted/rejected/unknown and target metadata.

## Errors / uncertainty
Target lost, focus uncertain, session locked, API failure, partial input or timeout yields failure/unknown. Never automatically repeat a potentially delivered input. Interaction must capture fresh evidence and verify postcondition.

## Security
Fail closed. Validate target/session immediately before input; do not allow arbitrary HWND/PID, coordinates or key codes from untrusted callers. Do not bypass UAC, secure desktop or OS protections. No credential entry or order placement.

## State / concurrency
Serialize input for a given desktop/session. Concurrent operations must not interleave key/button state. Release held input state on all exits when safe and report uncertainty if release cannot be confirmed.

## Lifecycle
Adapter is session-scoped, cancellation-aware and disposed on session loss. No persistent key/button state after operation completion.

## Traceability
Constitution §§1–2, 5–10, 22–24, 26–30, 40. Supporting CAPs: CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Allowlist positive/negative; prohibited order action denial; wrong target; focus loss; lock screen; concurrent input serialization; key-up cleanup; timeout after possible delivery; cancellation; no macro; fresh post-action verification owned by Interaction.

## Acceptance
Requires independent safety tests and real Windows input integration tests. This adapter cannot pass CAP-INT-001/002 alone. NOT PROVEN.

## Benchmark rubric
Compare low-level platform isolation with CPython and test rigor with pytest; not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
