# Window Focus Policy

**Specification ID:** INT-WINDOW-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the interaction policy for requesting, observing and maintaining focus on the already selected target window.

## Non-responsibilities
Does not select terminal identity, implement OS focus APIs, force focus against OS/user protections, or claim focus guarantees input delivery.

## Owner / consumers
Owner: 05-interaction. Consumers: 04-platform window adapter, 07-terminal, 14-safety, 06-observation and input action workflows.

## Allowed / forbidden dependencies
Allowed: selected target reference, session state, focus result contract and explicit authorization. Forbidden: focus stealing loops; hidden-window input; bypassing secure desktop; forcing focus over user/system policy; assuming foreground status remains stable.

## Inputs / outputs
Inputs: selected target/window generation, session state, focus policy, deadline and cancellation. Outputs: FOCUSED, NOT_FOCUSED, DENIED or UNKNOWN with timestamp and target reference.

## Contract
Focus request is bounded and policy-controlled. Re-observe focus immediately before input. Focus confirmation is a precondition only, not proof that the next input reached the intended control. Any focus loss invalidates pending input authorization and requires revalidation.

## Errors / uncertainty
OS denial, user switching, modal dialog, window minimized, session lock, foreground change or timeout yields NOT_FOCUSED/UNKNOWN. No repeated aggressive focus attempts.

## Security / privacy
Respect OS focus/secure-desktop boundaries and user control. Never steal focus to enter credentials or trigger order actions.

## State / concurrency
Focus state is ephemeral and scoped to target/session generation. Concurrent focus requests are serialized.

## Lifecycle
Stop focus monitoring on session loss and release notifications. Focus must be rechecked after any asynchronous wait or dialog.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-OBS-001, CAP-INT-001, CAP-INT-002, CAP-OPS-001.

## Tests
Focus granted/denied; user switches window; modal dialog; minimized target; lock/unlock; session disconnect; focus loss between check and input; repeated request bound; no hidden-window fallback.

## Acceptance
Requires real Windows desktop tests and evidence that input is blocked on focus uncertainty. NOT PROVEN.

## Benchmark rubric
Compare platform isolation with CPython and integration testing with pytest; no ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
