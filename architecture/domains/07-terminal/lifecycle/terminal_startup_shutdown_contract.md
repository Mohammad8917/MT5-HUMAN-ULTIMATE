# Terminal Startup and Shutdown Contract

**Specification ID:** TERM-LIFE-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the contract for observing and reporting MT5 terminal startup/shutdown milestones and the distinction between an observed state and an application-issued process-control command.

## Non-responsibilities
Does not launch, terminate, restart, log in to or configure MT5. It does not automate dialogs or manipulate accounts. This contract does not grant process-control authority.

## Owner and boundaries
Owner: 07-terminal. 04-platform owns process start/exit observation adapters. 16-application owns orchestration. 05-interaction owns any separately authorized visual interaction. Consumers: 06-observation and 18-validation. Forbidden dependencies: direct OS APIs, broker APIs, MT5 Python API, MQL5 bridge, credentials and direct persistence.

## Startup observation contract
Milestones may include PROCESS_DISCOVERED, EXECUTABLE_VERIFIED, MAIN_WINDOW_BOUND, TERMINAL_UI_VISIBLE, IDENTITY_VERIFIED and READY_FOR_OBSERVATION. Each milestone includes timestamp, evidence, generation and unmet prerequisites.

The word READY_FOR_OBSERVATION means only that the terminal identity and visual capture prerequisites are met. It does not mean broker-connected, account-authenticated or safe to trade.

## Shutdown observation contract
Milestones may include SHUTDOWN_REQUEST_OBSERVED, WINDOW_CLOSING_OBSERVED, PROCESS_EXIT_OBSERVED and CLEANUP_VERIFIED. A user/application request is not proof of process termination. Missing process/window evidence yields UNKNOWN, not STOPPED.

## Invariants
- Milestones are evidence-backed and ordered within a generation.
- Startup cannot skip mandatory identity verification.
- Shutdown does not complete until process/handle/resource cleanup assertions are satisfied by their owning adapters.
- A restart creates a new generation and invalidates previous snapshots.
- Duplicate or delayed events are idempotently classified; they cannot regress the current generation.
- No process start/stop side effect is implied by any milestone.
- No trading action is allowed in any lifecycle state.

## Input/output
Input: platform process/window events, terminal identity, generation, UI observation evidence, orchestration correlation ID. Output: immutable milestone event, startup/shutdown verdict, missing prerequisites and cleanup status.

## Errors
Distinguish startup timeout, process disappeared, window never bound, multiple candidate windows, shutdown requested but process remains, adapter failure, event order violation and cleanup unknown.

## Security and privacy
Do not store credentials or full account details. Process-control commands are outside this contract and must not be smuggled through event payloads.

## Concurrency and lifecycle
Events are append-only and generation-scoped. Concurrent startup/shutdown observations are reconciled by monotonic sequence and source timestamps. A late event from an old generation cannot overwrite a new generation.

## Traceability
CAP-OBS-001, CAP-OBS-002, CAP-OPS-001, CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Related 41-section identity, lifecycle, evidence and fail-closed requirements; exact IDs centrally mapped.

## Tests and acceptance
Test normal startup/shutdown observations, partial startup, crash, abrupt power/session loss, delayed events, duplicate events, process remains after close request, window disappears before process exit and restart races. Real Windows/MT5 system tests required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare lifecycle event semantics with CPython, contract tests with pytest and trace correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.