# Requirement — Constitution Section 04: Python Version and Compatibility

**Requirement record ID:** PLAT-REQ-SEC04  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Normative source:** ADR-PLAT-001; Constitution §4 pending harmonization.

## 1. Responsibility
Translate the approved Python-version decision into an auditable platform requirement record. This file does not independently set or override the policy.

## 2. Requirement statement
The product must declare Python 3.13 as its minimum supported version. Later stable minor releases are compatibility targets and may be declared supported only after the complete mandatory installation, dependency, build, test, packaging and target-platform matrix passes. Metadata, source syntax, dependencies, lockfile and CI must agree with the accepted support matrix.

## 3. Approved decision and source alignment
ADR-PLAT-001 records the product-owner decision: minimum Python 3.13; Python 3.12 is not supported; later stable versions are promoted only after full evidence; pre-release versions are not supported; free-threaded builds remain experimental. The current Constitution §4 still states the former 3.12 proposal and must be harmonized in its owning documentation scope. Until that source alignment and cross-domain updates are complete, release remains BLOCKED.

## 4. Owner and consumers
Owner: 04-platform. Consumers: 02-configuration, build tooling, CI, dependency governance, all package owners and release validation.

## 5. Inputs and outputs
Inputs: ADR-PLAT-001, approved interpreter versions, dependency support metadata, OS/architecture matrix, build and test results. Outputs: one machine-readable policy source and traceable evidence per supported tuple.

## 6. Constraints
No Python 3.12 support claim; no pre-release support claim; no syntax newer than Python 3.13 in shared source; no unguarded version-specific APIs; no unsupported dependency hidden by skip/ignore; no claim based on one interpreter or one OS. Latest stable Python is evaluated separately and promoted only after full proof.

## 7. Failure and uncertainty
Conflicting normative text, missing matrix cell, failed dependency, native-extension incompatibility or missing build evidence is OPEN/NOT PROVEN/FAIL as applicable; never PASS by inference.

## 8. Security and concurrency
Build tools and dependencies must be reviewed and reproducibly resolved. Free-threaded Python is a separate experimental matrix and requires validation of all native extensions and dependencies.

## 9. Tests and evidence
Clean environment installation; lock consistency; wheel/sdist build and install; full test/type/lint suite; Windows integration; exact interpreter patch and architecture; CI artifact tied to commit SHA.

## 10. Traceability
ADR-PLAT-001; Constitution §§4, 5, 8–10, 19, 22–24, 26–30 and 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001 and CAP-OPS-001.

## 11. Acceptance
PASS only after Constitution alignment, configuration/CI alignment and all required matrix cells pass. Current result: OPEN / NOT PROVEN. Release BLOCKED.

**Benchmark rubric:** CPython for interpreter compatibility; uv for lock/build reproducibility; Ruff for modern tooling; pytest for matrix rigor. This is not a ranking claim.
