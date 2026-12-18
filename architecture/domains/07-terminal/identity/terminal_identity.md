# Terminal Identity

**Specification ID:** TERM-ID-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the composite identity of the intended MT5 terminal instance by binding verified process identity, window identity and terminal generation into one immutable domain object.

## Non-responsibilities
Does not discover candidates, select among ambiguous terminals, inspect broker connectivity, determine readiness, capture screenshots, automate startup or authorize interaction.

## Owner and dependency boundary
07-terminal owns composite identity semantics. 04-platform owns OS process/window primitives. 06-observation consumes the identity as capture provenance; 08-chart consumes it as chart ownership context; 16-application orchestrates. Allowed dependencies: 03-contracts and public process/window adapter contracts. Forbidden: direct OS APIs, broker APIs, MT5 Python API, MQL5 bridge, UI automation and persistence internals.

## Composite contract
TerminalIdentity contains:
- terminal_instance_id and terminal_generation_id;
- process_identity_ref and window_identity_ref;
- executable/product identity disposition;
- terminal build metadata reference;
- identity policy version;
- evidence references and observation timestamps;
- identity verdict: VERIFIED, AMBIGUOUS, UNVERIFIED, INVALIDATED;
- stable reason codes and correlation reference.

All references must resolve to the same generation. A snapshot may carry this object by reference; it must not copy mutable process/window fields into a second competing identity source.

## Verification rules
- Process identity must be stronger than PID or process name alone.
- Window identity must be bound to the verified process and correct window role; title similarity is insufficient.
- Generation identity must be current and non-invalidated.
- Exactly one candidate must satisfy all mandatory assertions.
- Conflicting or missing evidence produces AMBIGUOUS/UNVERIFIED/INVALIDATED; no fallback to foreground window or first enumerated candidate.
- Identity expires when required freshness/continuity conditions fail.
- Terminal identity is distinct from broker identity, trading-server identity, connection state and account identity.

## Errors
Distinguish process/window mismatch, generation mismatch, multiple eligible candidates, missing evidence, stale identity, unsupported executable and adapter failure. Preserve failed assertion details without exposing sensitive data.

## Security and privacy
No credentials, account IDs or personal data in identity tokens. Opaque identifiers must be unguessable enough to prevent accidental collision but are not authorization tokens. Identity alone never grants UI input permission.

## State and concurrency
Immutable identity snapshots. Revalidation creates a new verdict or generation; no in-place mutation. Consumers must bind work to the exact identity/generation and recheck before sensitive operations.

## Traceability
CAP-OBS-001 primary identity capability; CAP-OBS-002 downstream capture; CAP-INT-001 authorization depends on but is not replaced by identity; CAP-OPS-001 and CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section requirement IDs to be resolved in the central traceability register.

## Tests and acceptance
Test wrong target, lookalike title, same title different executable, multiple MT5 instances, PID/HWND reuse, restart, stale evidence, generation mismatch, process-window mismatch and race between verification and capture. Real Windows/MT5 evidence required for target acceptance. Acceptance NOT PROVEN.

## Benchmark rubric
Compare explicit data contracts with Pydantic, immutable-state behavior with CPython and audit correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.