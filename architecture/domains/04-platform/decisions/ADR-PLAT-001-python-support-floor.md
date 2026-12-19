# ADR-PLAT-001 — Python Support Floor and Stable-Version Promotion

**Decision ID:** ADR-PLAT-001  
**Status:** APPROVED — PRODUCT REQUIREMENT RECORDED  
**Owner:** Project owner; platform policy owner: 04-platform  
**Date:** 2026-12-18  
**Scope:** MT5-HUMAN-ULTIMATE platform architecture and all Python packages

## Context

The `main` branch baseline of Engineering Constitution 2026 §§4 and 19 still states Python 3.12 as the proposed minimum and a 3.12–3.14 support line; that baseline conflicts with this product decision. The owning `01-foundation` branch has since harmonized §§4 and 19 with the approved minimum of Python 3.13. Because the harmonized branch has not been integrated into `main`, repository-wide/canonical integration is not yet complete. The explicit product requirement for MT5-HUMAN-ULTIMATE is a minimum of Python 3.13; Python 3.12 is not supported.

A support claim must be evidence-based. Merely allowing installation, using a recent interpreter locally, or passing tests on one operating system is not proof of compatibility.

## Decision

1. **Minimum supported Python version is 3.13.** Python 3.12 is not a supported runtime for this product.
2. **Later stable Python versions are compatibility targets.** Each new stable minor release must be evaluated promptly and may be promoted to supported only after the complete mandatory validation matrix passes.
3. **No automatic support claim:** a newly released interpreter remains evaluation-only until its exact matrix is green. Pre-release and development builds are never declared supported.
4. **Metadata must match proven support.** `requires-python` must declare a lower bound of `>=3.13` and an upper bound that excludes every not-yet-validated minor version. The upper bound is advanced only with accepted evidence for the next stable minor. Do not use an open-ended range that advertises untested future versions.
5. **Mandatory promotion evidence for each claimed Python minor:** clean dependency resolution/install; lock consistency; Ruff lint and format; strict type checking; complete unit/property/contract/integration/safety/security suites; wheel and sdist build/install; Windows target integration; packaged-artifact smoke tests; native-extension and dependency compatibility; exact interpreter patch, implementation, architecture, OS build, commit SHA and workflow artifact.
6. **Free-threaded builds remain a separate experimental track.** They are not included in the supported GIL-enabled matrix unless a separate ADR and full dependency/native-extension evidence approve them.
7. **No compatibility weakening:** skipped tests, broad ignores, relaxed assertions, unreviewed dependency pins or metadata widening cannot be used to manufacture a PASS.

## Consequences

- Domain specifications, project metadata, dependency constraints, CI matrices, developer documentation and release gates must use Python 3.13 as the minimum.
- Python 3.12 jobs may be retained temporarily only as non-blocking migration diagnostics; they must not be presented as supported or release-required.
- The latest stable Python release must be evaluated, but remains evaluation-only until all mandatory evidence is accepted.
- The owning `01-foundation` branch has harmonized Constitution §§4 and 19 with this decision. The `main` baseline still contains the older Python 3.12 wording until an explicitly authorized integration occurs; do not describe the repository-wide baseline as harmonized before then. This ADR does not authorize or perform a change to `main`.
- Domain 02-configuration owns the corresponding `requires-python` and lock/tool configuration changes; CI/release owners own matrix enforcement. This ADR does not authorize edits outside the 04-platform branch.

## Acceptance and evidence

This ADR settles the product policy decision only. It does **not** prove that any Python version, OS, dependency set, package artifact or runtime is currently compatible.

Required follow-up:
- verify and explicitly authorize integration of the already-harmonized `01-foundation` Constitution §§4 and 19 into `main`; until that integration, retain the recorded branch divergence and do not claim repository-wide harmonization;
- align 02-configuration metadata and lock/tool constraints;
- define the exact supported-version matrix from the versions actually tested;
- attach CI, Windows integration and built-artifact evidence for each claimed tuple;
- obtain independent validation sign-off.

**Current runtime compatibility:** NOT PROVEN.  
**Implementation:** NOT IMPLEMENTED.  
**Release:** BLOCKED until all required evidence and cross-domain updates pass.

## Review rubric

Use CPython for interpreter semantics, uv for reproducible environment/lock workflows, Ruff for lint/format integration, and pytest for matrix/fault-test discipline. These are focused engineering references, not a ranking or parity claim.
