# Terminal Readiness State

**Specification ID:** TERM-STATE-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define whether a verified terminal instance satisfies the prerequisites for a specific downstream visual-observation operation, based only on fresh and explicit evidence.

## Non-responsibilities
Does not certify broker connectivity, account login, market-data correctness, chart correctness, trading readiness or permission to execute UI actions/orders.

## Owner and consumers
Owner: 07-terminal. Consumers: 06-observation, 08-chart, 16-application and 18-validation. Depends on TerminalIdentity, lifecycle, build metadata, connection observation where relevant, and fresh evidence. Forbidden: broker APIs, MT5 Python API, MQL5 bridge, hidden market data, credentials, direct OS calls and trade logic.

## Readiness model
Readiness is operation-scoped, not a single universal boolean. ReadinessResult contains operation profile, terminal identity/generation, required prerequisite checks, passed/failed/unknown checks, evidence references, freshness, policy version and verdict: READY_FOR_DECLARED_OBSERVATION, NOT_READY, UNKNOWN or BLOCKED.

Example profiles may include visual capture, chart observation and approved navigation. Each profile must define its own prerequisites. This file does not grant authorization for mouse/keyboard interaction; 05-interaction owns that gate.

## Mandatory rules
- Current verified terminal identity and generation are required.
- The target window must be available under the approved capture policy.
- Build compatibility must be known for any build-specific capability.
- Evidence freshness and adapter health must pass.
- A minimized, inaccessible, ambiguous or stale target is NOT_READY/UNKNOWN according to evidence.
- Broker connection is not a prerequisite for observing the terminal UI unless a declared operation explicitly requires a displayed connection state; it must never be assumed.
- Any unknown mandatory prerequisite blocks readiness.
- Readiness expires on generation, build, window, display/session or policy change as applicable.

## Errors and uncertainty
Missing prerequisite, unsupported build, identity mismatch, stale evidence, inaccessible window, adapter failure and conflicting observations have stable reason codes. No default-ready behavior.

## State and concurrency
Immutable result tied to a specific terminal generation, operation profile and policy version. Re-evaluation produces a new result. Concurrent checks cannot combine evidence from different generations.

## Security and privacy
No secrets/account data. Readiness is not authorization and cannot bypass human confirmation or prohibited-action policy.

## Traceability
CAP-OBS-001, CAP-OBS-002, CAP-OPS-001, CAP-INT-001 (separate interaction authorization), CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section readiness/safety requirements to be mapped centrally.

## Tests and acceptance
Test all profiles, missing/unknown prerequisites, stale and mixed-generation evidence, minimized/inaccessible window, unsupported build, process restart, adapter failure and policy change. Real Windows/MT5 evidence required for target readiness claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare explicit validation outcomes with Pydantic, runtime behavior with CPython and negative/contract testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.