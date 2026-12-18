# Terminal Candidate Resolution

**Specification ID:** TERM-DISC-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define deterministic selection and ambiguity handling when discovery returns zero, one or multiple possible MT5 terminal candidates.

## Non-responsibilities
Does not scan arbitrary filesystems, install software, launch terminals, inspect broker networks, infer user intent, select an account or interact with MT5.

## Owner and dependencies
Owner: 07-terminal. Consumers: terminal identity, startup orchestration and 16-application. Allowed dependencies: discovery candidate records, approved identity evidence and public 03-contracts. Forbidden: direct OS calls, arbitrary filesystem traversal, credentials, network/broker APIs, UI automation and persistence internals.

## Inputs and outputs
Input: bounded candidate set; configured approved executable path if present; executable identity evidence; process/window evidence; product/version metadata; provenance and validation results. Output: ResolutionResult with SELECTED, NONE, AMBIGUOUS or REJECTED, selected candidate reference if unique, ranked evidence factors, rejected-candidate reasons and policy version.

## Resolution rules
- A configured path is a preference, not proof that the running process/window is the intended target.
- Candidate eligibility requires verified executable identity and a current process/window binding according to the approved identity policy.
- Title similarity, icon, installation directory or broker/server label alone cannot establish identity.
- Resolve only when exactly one candidate satisfies all mandatory identity assertions.
- Two or more eligible candidates produce AMBIGUOUS; do not silently choose the first, newest or foreground process.
- Zero eligible candidates produce NONE or REJECTED with reason codes.
- Candidate ordering must be deterministic and independent of filesystem/process enumeration order.
- A previously selected candidate is invalidated on process restart, PID/HWND reuse, executable replacement or generation change.

## Failure and uncertainty
Missing metadata, access denied, inaccessible process, stale window handle, inconsistent executable path and unsupported product build are explicit dispositions. Unknown evidence never upgrades eligibility.

## Security and privacy
Bound candidate count and inspection scope. Do not expose user profile paths or account identifiers in routine logs. Reject path traversal and untrusted executable substitution. Never launch a candidate as a side effect of resolution.

## State and lifecycle
Resolution is a pure evaluation over a frozen candidate set and versioned policy. No global selected-terminal singleton. A new discovery cycle produces a new result and correlation ID.

## Traceability
CAP-OBS-001 primary identity prerequisite; CAP-OPS-001 lifecycle; CAP-QUAL-001 quality; CAP-VAL-001 independent validation. Contract: CT-WIN-001, CT-ENG-001. Requirements: terminal discovery/identity and fail-closed requirements in the normative 41-section set; exact IDs to be registered centrally.

## Tests
Zero/one/many candidates; duplicate executable paths; same title different executable; same executable multiple instances; reordered input; stale PID/HWND; process restart; access denied; executable replacement; path traversal; unsupported product; deterministic repeatability. Target evidence required for Windows process/window identity assertions.

## Acceptance
No false unique selection in ambiguity fixtures; independent test evidence tied to target build and commit. Acceptance NOT PROVEN.

## Benchmark rubric
Compare deterministic selection and validation with CPython/Pydantic, negative testing with pytest and traceability with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.