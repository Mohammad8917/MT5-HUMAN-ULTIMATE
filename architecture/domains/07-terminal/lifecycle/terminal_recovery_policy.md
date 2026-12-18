# Terminal Recovery Policy

**Specification ID:** TERM-LIFE-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define how the application classifies and reports terminal availability after a failure or interruption, and when it may safely re-discover/revalidate a terminal generation.

## Non-responsibilities
Does not restart MT5, kill processes, relaunch applications, retry broker login, restore accounts, or perform automatic UI actions. Any future process-control capability requires a separately approved policy and explicit authorization.

## Owner and dependencies
Owner: 07-terminal. Consumers: 16-application and 18-validation; 06-observation consumes invalidation events. Allowed dependencies: lifecycle/identity contracts, 04-platform adapter results and 03-contracts. Forbidden: direct process control, OS APIs, broker/network APIs, credentials, MT5 Python API, MQL5 bridge and order actions.

## Recovery classifications
REVALIDATION_REQUIRED, DISCOVERY_REQUIRED, GENERATION_INVALIDATED, MANUAL_INTERVENTION_REQUIRED, RECOVERY_BLOCKED and RECOVERY_NOT_APPLICABLE. A recovery classification is not a command.

## Rules
- After process exit/restart, re-run discovery and identity validation; never reuse old PID/HWND/generation.
- After window loss or handle reuse, reacquire window identity through 04-platform and prove ownership by the same current process generation.
- After display/session interruption, invalidate geometry and capture freshness; require fresh observation before downstream use.
- After ambiguous candidate resolution, stop and require explicit user selection or policy clarification; never select the first candidate.
- After unsupported build/version or identity-integrity failure, block automated recovery and report the reason.
- Recovery retries are bounded, idempotent and observable. Retry count and backoff values remain OPEN until operational evidence and owner approval.
- Recovery cannot bypass human confirmation for sensitive UI actions.

## Inputs and outputs
Input: failure classification, prior terminal identity/generation, current discovery/adapter outcomes, failure timestamp and recovery policy version. Output: recovery disposition, invalidated references, required revalidation steps, retryability and audit event.

## Errors and uncertainty
Unknown failure cause, inconsistent process identity or incomplete discovery produces RECOVERY_BLOCKED. Do not treat repeated absence as proof of clean shutdown.

## Security and privacy
No credential reuse or login automation. Do not expose user-specific process paths in ordinary logs. Prevent retry storms and resource exhaustion.

## State and concurrency
One recovery coordinator per terminal instance/generation. Duplicate triggers are coalesced by idempotency key. A newer generation supersedes older recovery attempts; stale attempts cannot publish current state.

## Traceability
CAP-OBS-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CAP-INT-001 remains a separate authorization gate. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section recovery/lifecycle IDs to be resolved centrally.

## Tests and acceptance
Test process restart, PID reuse, HWND reuse, transient enumeration failure, permanent permission denial, display disconnect, unsupported build, retry exhaustion, duplicate triggers, cancellation, stale recovery completion and no hidden relaunch. Acceptance NOT PROVEN.

## Benchmark rubric
Compare bounded retry and cancellation with CPython, deterministic fault tests with pytest and operational trace context with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.