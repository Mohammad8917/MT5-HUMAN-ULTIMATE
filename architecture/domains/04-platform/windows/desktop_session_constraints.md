# Windows Desktop Session Constraints

**Specification ID:** PLAT-WIN-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define desktop-session conditions under which visual observation and authorized UI interaction may be attempted.

## Non-responsibilities
Does not identify the MT5 process, capture pixels, inject input, restore/focus windows or authorize actions.

## Owner / consumers
Owner: 04-platform. Consumers: 05-interaction, 06-observation and 07-terminal through session-capability contracts.

## Allowed / forbidden dependencies
Allowed: documented Windows session/display capability APIs behind an adapter. Forbidden: direct UI input from this policy file; hidden desktop/session switching; service-session assumptions; bypassing lock screen or access controls.

## Inputs / outputs
Inputs: session identity/type, interactive user state, lock/disconnect status, desktop availability, integrity level, display availability and permission status. Outputs: session capability snapshot with explicit supported/unsupported/unknown states.

## Contract
Visual interaction requires a confirmed interactive desktop session with the expected user/session context. Locked, disconnected, inaccessible or ambiguous sessions block capture-dependent actions. Session capability is time-sensitive and must be revalidated before state-changing input.

## Errors / uncertainty
Unknown session, API failure, session transition, lock/disconnect or permission denial returns UNKNOWN/BLOCKED. No fallback to a hidden desktop or service session.

## Security / privacy
Do not attempt to bypass workstation lock, consent, session isolation or OS security. Session identifiers are sensitive and must be redacted from user-facing logs.

## State / concurrency
Session snapshots are immutable and carry observation time. Session changes invalidate dependent window/capture/input capability state.

## Lifecycle
Subscribe/unsubscribe to session changes with bounded lifecycle; stop dependent work on lock/disconnect and release session-bound resources.

## Traceability
Constitution §§2, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-001, CAP-OBS-002, CAP-INT-001, CAP-INT-002, CAP-OPS-001.

## Tests
Interactive vs service session; lock/unlock; disconnect/reconnect; user switch; sleep/resume; permission failure; stale snapshot; race between validation and input; no hidden-session fallback.

## Acceptance
Requires real Windows desktop integration evidence and security review. NOT PROVEN.

## Benchmark rubric
Compare platform isolation with CPython and Windows-specific pytest integration practices. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
