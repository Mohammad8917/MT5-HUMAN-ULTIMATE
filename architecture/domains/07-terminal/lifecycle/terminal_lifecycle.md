# Terminal Lifecycle

**Specification ID:** TERM-LIFE-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the domain-level lifecycle state machine for a terminal instance after discovery and identity resolution, including observation of startup, runtime continuity, loss and termination.

## Non-responsibilities
Does not start/stop processes, perform OS operations, automate login, reconnect to a broker, or initiate trading actions. Those side effects remain outside this domain and are not enabled by this specification.

## Owner and dependencies
Owner: 07-terminal. Consumers: 16-application, 06-observation, 05-interaction, 18-validation. Allowed: public 03-contracts, process/window ports from 04-platform, observation evidence from 06-observation. Forbidden: direct OS APIs, broker APIs, MT5 Python API, MQL5 bridge, credentials, direct database access and circular dependencies.

## Lifecycle states
DISCOVERED, IDENTITY_PENDING, IDENTIFIED, STARTING_OBSERVED, RUNNING_OBSERVED, DEGRADED, STOPPING_OBSERVED, STOPPED_OBSERVED, LOST, UNKNOWN, FAILED.

These are observed/domain states, not commands. Transitions require new evidence or an explicit orchestration event. A state may not be promoted because a timeout elapsed or a previous state was successful.

## Transition invariants
- DISCOVERED → IDENTITY_PENDING → IDENTIFIED only after mandatory process/window assertions pass.
- RUNNING_OBSERVED requires a current generation and fresh evidence of the intended terminal window.
- Process exit, generation mismatch or lost window binding invalidates current runtime state.
- DEGRADED records partial availability without implying readiness.
- STOPPED_OBSERVED requires positive evidence of termination; absence from one incomplete enumeration is not sufficient.
- UNKNOWN is mandatory when evidence is unavailable or contradictory.
- Restart creates a new generation; prior connection/readiness/chart state is not inherited.
- Lifecycle state cannot authorize interaction or any order-related action.

## Inputs and outputs
Input: discovery result, terminal identity, generation events, process/window observations, fresh evidence, adapter health and timestamp. Output: immutable lifecycle event and current lifecycle snapshot with source references, reason codes and policy version.

## Failure semantics
Distinguish process exit, window loss, identity conflict, adapter unavailable, timeout, unsupported build, partial observation and invalid transition. No silent recovery or fabricated RUNNING state.

## State/concurrency
Events are ordered per terminal generation. Out-of-order observations are rejected or retained as historical evidence without changing current state. State snapshots are immutable. Concurrent observers cannot independently create conflicting current states.

## Security and privacy
No credentials or account data. Treat process/window metadata as untrusted. Do not execute commands as a consequence of state classification.

## Traceability
CAP-OBS-001, CAP-OBS-002, CAP-OPS-001, CAP-INT-001 (interaction requires separate authorization), CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Normative 41-section lifecycle/identity/safety requirements; exact IDs to be mapped centrally.

## Tests and acceptance
Test all valid/invalid transitions, restart and generation reset, process/window loss, partial enumeration, stale evidence, contradictory observations, concurrent events and recovery. Windows/MT5 system evidence required for target claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare explicit lifecycle state modeling with CPython and pytest state-machine testing; trace events with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.