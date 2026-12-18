# Python Runtime Compatibility Policy

**Specification ID:** PLAT-COMPAT-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Decision status:** OPEN — minimum-version conflict requires an approved ADR.

## 1. Single responsibility
Define how Python interpreter versions are evaluated, declared, tested and promoted to supported status for the product.

## 2. Non-responsibilities
Does not select dependency versions, implement packaging, or claim runtime compatibility from a successful local run. Does not silently override the Engineering Constitution.

## 3. Owner and consumers
Owner: 04-platform for runtime compatibility policy; 02-configuration owns project configuration metadata; CI/validation owns evidence collection. Consumers: build/release engineering, dependency governance, all Python package owners.

## 4. Normative conflict — must remain visible
The current Engineering Constitution §§4 and 19 proposes Python 3.12–3.14 as the supported line and Python 3.15 as evaluation-only. The project owner's stated target for this architecture is minimum Python 3.13 with support for later stable releases. These statements conflict. Neither this file nor an implementation change may resolve the conflict by assumption.

Required resolution: an ADR approved by the project owner must choose the minimum version, supported stable-version window, metadata range, CI matrix and deprecation policy. Until then, the support declaration is OPEN and release acceptance is BLOCKED. The user's desired 3.13 minimum is recorded as a proposal, not as an already approved repository policy.

## 5. Evaluation vs supported
A Python version is supported only after the complete required matrix passes installation, dependency resolution, build, type/lint/test, platform integration, packaging and smoke tests on each claimed OS/architecture. A version merely tested in one job is evaluation-only. Pre-release interpreters are never advertised as supported.

The stable latest interpreter may be evaluated promptly, but support is not automatic: native extensions, dependencies, runtime behavior and packaging must all pass. Python 3.15 is explicitly evaluation-only under the current Constitution until the ADR and full evidence say otherwise.

## 6. Language and API policy
Shared source must run on the declared minimum. New syntax and standard-library APIs are prohibited unless available at that minimum or guarded behind an explicit compatibility adapter with tests. Features such as t-strings or other version-specific syntax must not enter shared source before the minimum version is formally raised and the full matrix is updated.

Use typing and standard-library features according to the supported floor. Avoid version checks scattered through business logic; centralize capability detection in platform adapters. Do not use implementation details of CPython as portable guarantees.

## 7. Inputs / outputs
Inputs: approved ADR, requires-python, lockfile, CI matrix, supported OS/architecture matrix, dependency metadata, build/test reports. Outputs: machine-verifiable support declaration, compatibility matrix, and evidence record for each supported tuple.

## 8. Errors and uncertainty
Missing interpreter, dependency incompatibility, native extension failure, unsupported OS, or incomplete test run means NOT PROVEN or FAIL. Never widen metadata to make installation appear successful. No silent skip of unsupported runtime jobs.

## 9. Security and supply chain
Pin and review build tools; verify dependency provenance and hashes through the approved lock/build process. Avoid executing untrusted package build code without isolation. Record interpreter implementation, exact patch version, architecture and build mode.

## 10. Concurrency / free-threading
Free-threaded builds are a separate experimental matrix. They are not supported merely because application code uses locks. Every native extension and dependency must be validated under the exact build; race, reentrancy, callback and resource-lifecycle tests are required before promotion.

## 11. Traceability
Constitution §§4, 5, 8–10, 19, 22–24, 26–30 and 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001 and CAP-OPS-001. CAP IDs express quality/operations evidence, not a direct product capability owned solely by this file.

## 12. Required tests and acceptance evidence
Clean environment install; lockfile consistency; wheel and sdist build/install; unit/property/contract/integration suites; Ruff and strict type checking; dependency/native-extension audit; Windows integration; supported-version CI matrix; smoke tests against built artifacts; free-threaded evaluation kept separate.

## 13. Benchmark rubric
Use CPython for interpreter semantics and compatibility discipline; uv for reproducible environment/lock workflows; Ruff for modern lint/format integration; pytest for matrix and test rigor. Compare applicable practices only; no ranking or parity claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. **Architecture review:** OPEN pending owner-approved ADR. Release BLOCKED.
