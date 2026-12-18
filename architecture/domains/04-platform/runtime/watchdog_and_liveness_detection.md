# Watchdog and Liveness Detection

**Specification ID:** PLAT-RUNTIME-013  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define bounded liveness monitoring for owned runtime components and detection of stalled progress.

## Non-responsibilities
Does not equate liveness with readiness, decide business correctness, automatically restart MT5, or terminate an ambiguous process.

## Owner / consumers
Owner: 04-platform. Consumers: 16-application lifecycle coordinator, resource owners and diagnostics through health contracts.

## Allowed / forbidden dependencies
Allowed: monotonic clock, component heartbeat/progress contract and bounded diagnostic channel. Forbidden: watchdog that blocks the component it monitors; process-name-only termination; unbounded polling; interpreting absence of a heartbeat as proof of crash without timeout policy.

## Inputs / outputs
Inputs: component identity, expected progress signal, heartbeat interval, timeout, grace period and action policy. Outputs: ALIVE, STALLED, UNRESPONSIVE or UNKNOWN with evidence and time bounds.

## Contract
Heartbeat and progress are distinct. A component may be alive but stalled. Thresholds require measured workload and approved values; this file does not invent numeric intervals. Watchdog action is initially diagnostic and safe-stop notification only. Restart/termination requires separate explicit authorization and process ownership proof.

## Errors / uncertainty
Clock failure, missed heartbeat, scheduler starvation and monitor failure are distinguishable. A watchdog that cannot observe the target reports UNKNOWN and must not claim healthy.

## Security / privacy
Prevent watchdog input spoofing and resource-exhaustion through excessive probes. Logs redact sensitive process arguments and paths.

## State / concurrency
Watchdog sampling is isolated from monitored component locks and execution thread. State snapshots are immutable and timestamped.

## Lifecycle
Watchdog starts after component identity is established and stops before its own dependencies are released. Monitoring has a bounded shutdown deadline and cannot keep the process alive indefinitely.

## Traceability
Constitution §§6–10, 8, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Heartbeat success; stalled worker; monitor thread failure; scheduler delay; false-positive control; threshold boundaries; clock jump; target identity mismatch; shutdown; no unauthorized restart or termination.

## Acceptance
Requires calibrated thresholds, representative workload, false-positive analysis and Windows runtime fault evidence. NOT PROVEN.

## Benchmark rubric
Compare telemetry/liveness concepts with OpenTelemetry Python and runtime behavior with CPython; use pytest for fault injection. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
