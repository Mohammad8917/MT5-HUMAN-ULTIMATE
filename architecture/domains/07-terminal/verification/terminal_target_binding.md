# Terminal Target Binding

**Specification ID:** TERM-VERIFY-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the immutable binding that associates one approved terminal identity/generation with a specific downstream capture or interaction request, preventing accidental retargeting between validation and use.

## Non-responsibilities
Does not perform window focus, capture, mouse/keyboard input, action authorization or post-action verification. Those are owned by 04-platform, 06-observation and 05-interaction respectively.

## Owner and dependency boundary
Owner: 07-terminal. Consumers: 06-observation capture, 05-interaction target selection, 08-chart and 16-application. Allowed dependencies: TerminalIdentity, TerminalGenerationIdentity, WindowIdentity and public contracts from 03-contracts. Forbidden: direct OS calls, raw mutable HWND use without adapter validation, MT5 Python API, MQL5 bridge, broker APIs and order actions.

## Binding contract
TerminalTargetBinding contains binding ID, terminal instance/generation, process identity reference, window identity reference, intended operation scope, created/expiry time, identity policy version, evidence references and binding status: VALID, EXPIRED, INVALIDATED, AMBIGUOUS or UNKNOWN.

The binding is a scoped reference, not a bearer authorization token. It must not be reused across terminal generations or for an operation outside its declared scope.

## Binding rules
- Create only from VERIFIED terminal identity and current generation.
- Bind exactly one process and one approved main-window identity.
- Before capture or interaction, the owning adapter revalidates the native handle/process association and generation.
- Any PID/HWND reuse, process exit, window replacement, target ambiguity or generation change invalidates the binding.
- A binding does not prove foreground focus, capture freshness, chart identity or human approval.
- A binding cannot be widened from observation to interaction or from navigation to a different operation class.
- Expired/invalidated binding fails closed; no silent rebind to another window.

## Errors and uncertainty
Distinguish identity unverified, generation mismatch, window stale, operation scope mismatch, expired, ambiguous candidate, adapter revalidation failure and target changed during use.

## Security and privacy
Use opaque binding IDs; do not expose credentials/account data. Prevent caller modification of scope, generation and expiry. Binding creation does not grant authorization.

## State and concurrency
Immutable binding; invalidation is an explicit event. Concurrent requests use distinct correlation IDs and cannot mutate shared binding scope. Revalidation/use race is handled by adapter-level atomicity or fail-closed recheck; exact platform mechanism belongs to 04-platform.

## Traceability
CAP-OBS-001 primary; CAP-OBS-002 capture dependency; CAP-INT-001 separate authorization and allowlist; CAP-INT-002 post-action verification; CAP-OPS-001; CAP-VAL-001. Contracts CT-WIN-001, CT-WIN-002 and CT-INT-001 (interaction consumes binding but does not depend on private terminal implementation). Exact 41-section IDs to be mapped centrally.

## Tests and acceptance
Test binding creation from verified/unverified identity, scope mismatch, expiry, generation change, PID/HWND reuse, retarget attempt, target change between check/use, multiple terminals and adapter failure. Windows/MT5 integration evidence required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare immutable contract design with Pydantic, concurrency/time semantics with CPython and fault-injection tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.