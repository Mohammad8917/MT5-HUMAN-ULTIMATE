# Windows Process Adapter Boundary

**Specification ID:** PLAT-WIN-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Expose minimal Windows process inspection and controlled lifecycle primitives through typed platform-neutral contracts.

## Non-responsibilities
Does not decide which process is the target MT5 terminal, own terminal-specific identity rules, launch/restart MT5, or perform order actions.

## Owner / consumers
Owner: 04-platform. Consumer: 07-terminal for terminal-specific identity and 16-application only through composition-root wiring.

## Allowed / forbidden dependencies
Allowed: documented Windows process APIs behind this adapter; 03-contracts process identity/result types. Forbidden: process-name-only targeting; shell command concatenation; broad process termination; arbitrary executable launch; MT5 Python API/MQL5 bridge.

## Inputs / outputs
Inputs: constrained process query or approved process lifecycle request with canonical executable policy and structured arguments. Outputs: immutable process snapshot including PID, creation/start identity, executable identity/path when available, owner context, state and query timestamp.

## Contract
PID is not globally stable and must be paired with process creation identity to detect reuse. Executable path and signer/hash evidence are validated according to terminal-domain policy. Access-denied fields remain unknown; they are not inferred. This adapter reports facts and does not decide terminal identity.

## Errors / uncertainty
Access denied, process exit during query, PID reuse, partial metadata, path unavailable and API failure are distinct. Ambiguous identity must block dependent actions.

## Security / privacy
Least privilege; do not elevate automatically. Validate paths and avoid shell. Redact command-line secrets and user-specific paths from logs. No process injection or memory inspection.

## State / concurrency
Snapshots are immutable. Handles are scoped and not shared across threads without explicit contract. Process exit races are represented explicitly.

## Lifecycle
Close process handles deterministically. Any launch/termination operation must be separately authorized and owner-scoped; no implicit restart.

## Traceability
Constitution §§2, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
PID reuse; process exits during query; spoofed executable name; path mismatch; access denied; Unicode/space path; shell injection attempt; handle cleanup; process enumeration bounds; no terminate on ambiguous identity.

## Acceptance
Requires real Windows process integration tests and security review. Terminal target acceptance remains owned by 07-terminal. NOT PROVEN.

## Benchmark rubric
Compare process semantics with CPython subprocess APIs and security testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
