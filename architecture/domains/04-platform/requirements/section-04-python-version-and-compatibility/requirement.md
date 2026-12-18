# Requirement — Constitution Section 04: Python Version and Compatibility

**Requirement record ID:** PLAT-REQ-SEC04  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, §4; read together with §19.

## 1. Responsibility
Translate the normative Python-version and compatibility policy into an auditable platform requirement record. This file does not independently set or override the policy.

## 2. Requirement statement
The product must declare a single approved Python support floor and support window. Shared source, dependencies, packaging and CI must agree with that declaration. A version is not supported until installation, build, tests and target-platform evidence pass.

## 3. Current unresolved decision
Constitution §4 proposes Python 3.12–3.14; the project owner's target for this architecture is minimum 3.13 and future stable versions after validation. The conflict is OPEN. An owner-approved ADR must settle the minimum, upper support window, metadata, CI matrix and deprecation rule. Do not edit metadata or claim support as a workaround.

## 4. Owner / consumers
Owner: 04-platform. Consumers: 02-configuration, build tooling, CI, dependency governance, all package owners and release validation.

## 5. Inputs / outputs
Inputs: approved ADR, interpreter versions, dependency support metadata, OS/architecture matrix, build and test results. Outputs: one machine-readable policy source and traceable evidence per supported tuple.

## 6. Constraints
No pre-release support claim; no syntax newer than the approved floor; no unguarded version-specific APIs; no unsupported dependency hidden by skip/ignore; no claim based on one interpreter or one OS. Latest stable Python is evaluated separately and promoted only after full proof.

## 7. Failure and uncertainty
Conflicting policy, missing matrix cell, failed dependency, native-extension incompatibility or missing build evidence is OPEN/NOT PROVEN/FAIL as applicable; never PASS by inference.

## 8. Security / concurrency
Build tools and dependencies must be reviewed and reproducibly resolved. Free-threaded Python is a separate experimental matrix and requires validation of all native extensions and dependencies.

## 9. Tests and evidence
Clean environment installation; lock consistency; wheel/sdist build and install; full test/type/lint suite; Windows integration; exact interpreter patch and architecture; CI artifact tied to commit SHA.

## 10. Traceability
Constitution §§4, 5, 8–10, 19, 22–24, 26–30, 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001.

## 11. Acceptance
PASS only after ADR approval and all required matrix cells pass. Current result: OPEN / NOT PROVEN. Release BLOCKED.

**Benchmark rubric:** CPython for interpreter compatibility; uv for lock/build reproducibility; Ruff for modern tooling; pytest for matrix rigor. This is not a ranking claim.
