# Windows Version Support Policy

**Specification ID:** PLAT-COMPAT-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## 1. Single responsibility
Define the supported Windows desktop environment declaration and the evidence required before claiming compatibility.

## 2. Non-responsibilities
Does not implement window management, capture, input, process control, installer behavior, or Windows UI. Does not infer support from the developer workstation alone.

## 3. Owner and consumers
Owner: 04-platform. Consumers: Windows adapters, packaging/release, CI, observation and interaction domains through platform-neutral contracts.

## 4. Supported environment declaration
The current product priority is Windows/PC with a visible MT5 desktop session. Exact Windows editions/builds, x64/ARM64 scope, display-session constraints, and minimum OS version must be explicitly approved and recorded in the compatibility matrix before a support claim. Do not invent a minimum Windows build in this specification.

## 5. Inputs / outputs
Inputs: OS edition/build, architecture, session type, display topology, DPI/scaling, permissions, Python runtime tuple, MT5 target build identity, and adapter capability probes. Outputs: a compatibility verdict with exact tested tuple, limitations and evidence reference.

## 6. Contracts and capability probing
Platform adapters expose capabilities through typed contracts. OS version strings are diagnostic metadata, not sufficient proof that an API or behavior works. Feature availability must be probed and validated. Unknown capability returns unsupported/unknown and blocks dependent operations.

## 7. Failure behavior
Unsupported build, remote/disconnected session, inaccessible desktop, missing permissions, unavailable display, incompatible architecture, or unknown API behavior must produce a typed failure. No automatic fallback to an unreviewed API or hidden terminal access.

## 8. Security
Use least privilege. Do not disable UAC, security controls, endpoint protection or session isolation. Validate executable identity and process target before any UI operation. Never use shell-concatenated commands or accept arbitrary executable paths from untrusted input.

## 9. State / concurrency / lifecycle
OS metadata snapshots are immutable per probe. Display/session changes invalidate affected capabilities and coordinate mappings. Resource-owning adapters must stop safely on session loss and release handles.

## 10. Traceability
Constitution §§2, 4–10, 19, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-001, CAP-OBS-002, CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 as applicable.

## 11. Required tests
Windows CI on every claimed OS/build/architecture; real desktop integration tests; session lock/unlock and disconnect; DPI/multi-monitor changes; permissions; process identity collision; API unavailable; focus loss; display topology change; clean install/build and smoke test.

## 12. Acceptance evidence
Publish exact tested matrix, runner/device identity, Windows build, Python patch, dependency lock, MT5 build where relevant, workflow run and commit SHA. A generic “Windows supported” statement without tuple-level evidence is invalid.

## 13. Benchmark rubric
Compare OS compatibility isolation with CPython platform abstractions, uv packaging behavior, and pytest platform-marked testing. Domain-specific comparison only; not a ranking claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. Release BLOCKED until supported tuples are explicitly approved and proven.
