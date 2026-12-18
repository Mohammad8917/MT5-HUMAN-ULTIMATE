# Terminal Identity Verification

**Specification ID:** TERM-VERIFY-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Specify independent verification assertions proving that a TerminalIdentity accurately binds the intended MT5 process, main window and current generation.

## Non-responsibilities
Does not perform discovery, supply OS identity primitives, authorize interaction, start/stop processes or assert broker authentication.

## Owner and dependencies
Owner: 07-terminal. Independent verification responsibility: 18-validation owns acceptance verdicts; 07-terminal provides testable contract and evidence. Depends on 03-contracts, 04-platform adapter evidence and domain identity records. Forbidden: implementation-private shortcuts, direct OS APIs in domain logic, MT5 Python API, MQL5 bridge, broker network and trade actions.

## Verification assertions
1. The selected executable is the expected MT5 product under the approved executable-identity policy.
2. Process identity includes a start-instance discriminator; PID alone is rejected.
3. Main window is bound to the same process instance and generation.
4. Candidate resolution is unique; ambiguous instances are not auto-selected.
5. Window handle reuse and process restart invalidate old identity.
6. All identity evidence is fresh and provenance-linked.
7. Terminal generation is current and has not been invalidated.
8. Build metadata source conflicts are explicit.
9. No broker/account credentials are accessed.
10. No MT5 Python API, MQL5 bridge, network market-data source or order-related action is invoked.

## Verification output
IdentityVerificationReport contains report ID, terminal/generation reference, commit/build/test environment, assertions executed, PASS/FAIL/BLOCKED/NOT PROVEN per assertion, evidence hashes, failure reasons, verifier identity and timestamp. Aggregate PASS is allowed only if every mandatory assertion passes. Missing target evidence is NOT PROVEN or BLOCKED according to the actual prerequisite state.

## Adversarial cases
Lookalike title, renamed executable, same executable multiple instances, PID reuse, HWND reuse, child dialog mistaken for main window, foreground theft, process/window race, partial enumeration, permission denial, stale cache, executable replacement and conflicting UI metadata.

## Security and privacy
Test evidence must be sanitized. Do not collect credentials or full account details. Test harness cannot expose a production bypass or silently substitute a mock for a target test.

## Concurrency and lifecycle
Verification binds to a frozen identity/generation snapshot. Any generation change during verification invalidates the verdict and requires a new run.

## Traceability
CAP-OBS-001 primary; CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Normative PH-01 Capability Acceptance Matrix §§1–4, CAP-OBS-001. Exact 41-section requirement IDs to be mapped centrally.

## Required tests and evidence
Unit/contract tests for composite identity, adversarial fixtures, Windows adapter conformance, repeated independent runs, real MT5 target evidence, negative denial records and reproducibility tied to exact commit/build. A mocked process/window test is not target acceptance.

## Acceptance
Independent verifier must reproduce the result and inspect evidence. Acceptance NOT PROVEN until CAP-OBS-001 and applicable cross-capability gates PASS.

## Benchmark rubric
Compare test independence and negative coverage with pytest, contract validation with Pydantic and provenance with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.