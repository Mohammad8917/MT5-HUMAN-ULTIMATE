# Process Identity

**Specification ID:** TERM-ID-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the evidence model for identifying one running MT5 process instance and distinguishing it from other processes, reused process IDs and restarted instances.

## Non-responsibilities
Does not enumerate processes itself, inspect arbitrary process memory, inject into a process, launch/terminate processes, authenticate a broker or expose account data.

## Owner and boundary
07-terminal owns semantic identity and generation rules. 04-platform owns OS process enumeration and executable metadata adapters. Consumers: terminal identity, discovery resolution, capture target binding and lifecycle. Allowed dependencies: 03-contracts and 04-platform public process-identity port. Forbidden: direct Win32/CIM/subprocess calls, MT5 Python API, MQL5 bridge, network clients and direct storage.

## Identity model
ProcessIdentity includes process ID, process-start identity (creation timestamp or stronger platform token), executable canonical path, executable file identity/hash/signature result where available, product identity, observed process name, adapter provenance, observation time and confidence/disposition. PID alone is never a stable identity. Executable path alone is never sufficient when multiple instances exist.

A process instance is represented by a composite identity and a generation token. The generation changes when process start identity changes, executable identity changes or the platform adapter cannot prove continuity.

## Invariants
- A PID reused after process exit is a different process instance.
- Path normalization must be deterministic and platform-aware.
- Executable identity verification must distinguish missing, unsigned, invalid signature and unavailable signature checks; unavailable is not PASS.
- A title or process display name cannot override a contradictory executable identity.
- Process access denial or incomplete metadata yields UNKNOWN/UNVERIFIED, never a weakly accepted target.
- Process identity does not prove a specific top-level window or chart; those are separate bindings.

## Errors and uncertainty
Classify process exited, PID not found, PID reused, inaccessible process, executable path unavailable, executable changed, signature unavailable/invalid, metadata timeout and adapter inconsistency. Preserve the observed facts and failed checks.

## Security and privacy
No process injection, memory reading or credential scraping. Protect user-specific executable paths in logs. Reject path traversal and untrusted adapter data. No privilege escalation.

## State and concurrency
Identity values are immutable. Revalidation compares the complete composite identity. A check/use race must be closed by generation-aware binding at capture/action boundary; a stale result cannot authorize later work.

## Traceability
CAP-OBS-001 primary identity prerequisite (shared responsibility with 04-platform); CAP-OBS-002 dependent capture; CAP-OPS-001 lifecycle; CAP-QUAL-001; CAP-VAL-001. Contract CT-WIN-001 and CT-ENG-001. Exact 41-section IDs must be resolved centrally.

## Tests and acceptance
Test PID reuse, process restart, same filename/different executable, path aliases, inaccessible process, invalid/unavailable signature, metadata race, multiple MT5 instances and stale identity reuse. Windows target evidence required; mocks prove composite identity logic only. Acceptance NOT PROVEN.

## Benchmark rubric
Compare robust data modeling with Pydantic, runtime/process semantics with CPython and negative testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.