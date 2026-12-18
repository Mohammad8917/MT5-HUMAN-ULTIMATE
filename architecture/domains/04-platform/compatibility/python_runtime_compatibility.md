# Python Runtime Compatibility Policy

**Specification ID:** PLAT-COMPAT-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Decision:** ADR-PLAT-001 APPROVED — minimum Python 3.13; runtime support NOT PROVEN.

## 1. Single responsibility
Define how Python interpreter versions are evaluated, declared, tested and promoted to supported status for the product.

## 2. Non-responsibilities
Does not select dependency versions, implement packaging, or claim runtime compatibility from a successful local run. Does not own the authoritative Constitution text or configuration metadata.

## 3. Owner and consumers
Owner: 04-platform for runtime compatibility policy. 02-configuration owns project metadata and lock/tool configuration; CI/release owns matrix execution and evidence. Consumers: all Python package owners, build/release engineering and dependency governance.

## 4. Normative decision
ADR-PLAT-001 records the product-owner decision:
- Minimum supported Python version: **3.13**. Python 3.12 is not supported.
- Later stable minor releases are compatibility targets and become supported only after the complete mandatory matrix passes.
- Pre-release/development builds are not supported.
- `requires-python` must have a lower bound of `>=3.13` and an upper bound excluding unvalidated minor releases; advance that upper bound only after evidence-based promotion.
- Free-threaded builds remain experimental and require a separate approval/evidence track.

The current Engineering Constitution §§4 and 19 still contain the former 3.12 floor. ADR-PLAT-001 resolves the product decision, but the authoritative Constitution text must be harmonized in its owning documentation scope before release approval. This domain file does not silently edit or override that source.

## 5. Evaluation vs supported
A version is supported only after clean installation, dependency resolution, build, lint/format, strict type checking, full tests, platform integration, packaging and built-artifact smoke tests pass for each claimed OS/architecture tuple. A single CI job or local run is insufficient.

The latest stable interpreter must be evaluated promptly. It remains evaluation-only until the full matrix passes and the metadata upper bound is deliberately advanced. Python 3.12 is outside the product support policy; Python versions later than the highest validated minor remain evaluation-only.

## 6. Language and API policy
Shared source must run on Python 3.13. Syntax and standard-library APIs unavailable in 3.13 are prohibited in shared source unless isolated behind an explicit compatibility adapter with tests. Version-specific syntax such as t-strings must not enter shared source before the minimum is formally raised and the full matrix is updated.

Avoid scattered version checks in business logic; centralize capability detection in platform adapters. Do not treat CPython implementation details as portable guarantees.

## 7. Inputs and outputs
Inputs: ADR-PLAT-001, `requires-python`, lockfile, CI matrix, supported OS/architecture matrix, dependency metadata, build/test reports. Outputs: machine-verifiable support declaration, compatibility matrix and evidence record for each supported tuple.

## 8. Errors and uncertainty
Missing interpreter, dependency incompatibility, native-extension failure, unsupported OS or incomplete test run means NOT PROVEN or FAIL. Never widen metadata to make installation appear successful. No silent skip of unsupported runtime jobs.

## 9. Security and supply chain
Pin and review build tools; verify dependency provenance and hashes through the approved lock/build process. Avoid executing untrusted package build code without isolation. Record interpreter implementation, exact patch version, architecture and build mode.

## 10. Concurrency and free-threading
Free-threaded builds are a separate experimental matrix. They are not supported merely because application code uses locks. Every native extension and dependency must be validated under the exact build; race, reentrancy, callback and resource-lifecycle tests are required before promotion.

## 11. Traceability
ADR-PLAT-001; Engineering Constitution §§4, 5, 8–10, 19, 22–24, 26–30 and 40; supporting CAPs CAP-QUAL-001, CAP-VAL-001 and CAP-OPS-001. CAP IDs express supporting quality/operations evidence, not sole ownership or acceptance.

## 12. Required tests and acceptance evidence
Clean environment install; lockfile consistency; wheel and sdist build/install; unit/property/contract/integration/safety/security suites; Ruff; strict type checking; dependency/native-extension audit; Windows integration; exact supported-version CI matrix; smoke tests against built artifacts; free-threaded evaluation kept separate.

## 13. Benchmark rubric
Use CPython for interpreter semantics and compatibility discipline; uv for reproducible environment/lock workflows; Ruff for modern lint/format integration; pytest for matrix and test rigor. Compare applicable practices only; no ranking or parity claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. **Architecture review:** ADR recorded; cross-domain alignment and runtime evidence remain required. Release BLOCKED.
