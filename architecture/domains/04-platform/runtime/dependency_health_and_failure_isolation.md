# Dependency Health and Failure Isolation

**Specification ID:** PLAT-RUNTIME-005  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define health-state reporting and fault-containment rules for runtime dependencies used by platform adapters.

## Non-responsibilities
Does not decide business-level service health, own application readiness orchestration, or automatically restart arbitrary dependencies.

## Owner / consumers
Owner: 04-platform. Consumers: 16-application, 05-interaction, 06-observation, 07-terminal and diagnostics through typed health contracts.

## Allowed / forbidden dependencies
Allowed: health contracts in 03-contracts, explicit dependency descriptors and bounded probes. Forbidden: probing through destructive operations; dependency health depending on presentation; hidden network health checks; treating process-alive as functionally healthy.

## Inputs / outputs
Inputs: dependency identity/version, required capability, probe deadline, expected state and failure policy. Outputs: HEALTHY, DEGRADED, UNAVAILABLE or UNKNOWN with timestamp, evidence and reason code.

## Contract
A health probe must be bounded, side-effect-free or explicitly declared safe, and scoped to the capability actually required. Liveness, readiness and capability health are distinct. A dependency may be alive but unusable. Unknown health must not be interpreted as healthy.

## Failure behavior
Probe timeout, crash, malformed response, incompatible version or partial capability failure is recorded and propagated. Isolation prevents one failed optional component from corrupting unrelated state; mandatory dependency failure blocks dependent work. No infinite retry or automatic fallback to an unapproved provider.

## Security / privacy
Probe data must not expose credentials, account identifiers, screenshots or sensitive paths. Health endpoints are not remotely exposed by default.

## State / concurrency
Health snapshots are immutable and timestamped. Concurrent probes are bounded and deduplicated only when sharing semantics are explicit. Stale health expires by policy.

## Lifecycle
Probe tasks have deadlines and cancellation. Circuit-breaker behavior, if later adopted, must define open/half-open/closed transitions and must not hide recovery evidence.

## Traceability
Constitution §§1, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 and applicable CAP-OBS-001/002.

## Tests
Healthy/unhealthy/unknown; timeout; stale snapshot; process alive but capability broken; partial dependency; malformed result; probe side effects; concurrency storm; recovery; isolation from dependent workflows.

## Acceptance
Requires contract tests, fault injection, stale-health tests and operational evidence. NOT PROVEN.

## Benchmark rubric
Compare health and failure-isolation semantics with OpenTelemetry Python and pytest fault testing; use CPython resource semantics where relevant. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
