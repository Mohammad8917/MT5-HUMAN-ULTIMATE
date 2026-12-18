# Requirement Decomposition — Section 09: CI, Packaging and Release

- **Requirement ID:** APP-REQ-009
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 9
- **Owner:** 16-application (release orchestration); CI/build/security owners retain their implementation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Requirement intent
Provide a reproducible, auditable delivery pipeline that validates source, dependencies, tests, platform/Python compatibility, build artifacts and release provenance before any release decision.

## In scope
- Reproducible installation from the committed lockfile.
- Ruff lint and format checks; strict type checking.
- Unit, property, contract, integration, safety and security tests in appropriate runners.
- Declared OS/Python support matrix, including real Windows runner for MT5-dependent checks.
- Coverage/branch reporting, dependency/secret/security scanning.
- Wheel and sdist build, installation and smoke tests.
- CI artifacts recording commit SHA, package/runtime version, Python version and test summary.
- Release evidence tied to reviewed commit and green mandatory gates.

## Normative constraints
A failed mandatory gate is red. No continue-on-error, unjustified conditional skip, weakened assertion or silent test omission. Absence of MT5 on a runner is BLOCKED/NOT PROVEN for target-runtime claims, never PASS. Release is from reviewed commit only; provenance/signing maturity must be recorded accurately.

## Application responsibility
Aggregate gate results and produce a release-readiness report. Application does not own CI workflow implementation, sign artifacts, publish releases, merge PRs or approve release on behalf of the owner.

## Acceptance criteria
1. Every mandatory gate has an identified result and evidence reference.
2. Build artifacts install and smoke-test from a clean environment.
3. Supported matrix results are complete and attributable to exact commit.
4. Skips/exclusions are visible, justified and approved.
5. Mandatory red/unknown gate blocks readiness.
6. No aggregate percentage changes a failed verdict to PASS.

## Required tests/evidence
Pipeline policy tests; clean lockfile install; lint/format/type/test/build outputs; OS/Python matrix; artifact hashes; security scan reports; real Windows/MT5 evidence for dependent claims; independent release review.

## Traceability
- **Normative:** Constitution Section 9 and Section 40 release gates.
- **CAPs:** CAP-QUAL-001 and CAP-VAL-001.
- **Contracts:** CT-VAL-001, CT-ENG-001.
- **Related files:** delivery/release_readiness_workflow.md and operations/operational_status_reporting.md.

## Out of scope
Automatic release, automatic merge, bypassing approval, or claiming supply-chain signing/provenance before it is implemented and verified.

**Disposition:** Requirement specification only; implementation and acceptance NOT PROVEN.