# Requirement — Constitution Section 19: Python Version Policy

**Requirement record ID:** PLAT-REQ-SEC19  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, §19, in conjunction with §4.

## 1. Responsibility
Capture the decision procedure and compatibility evidence required to maintain the Python version policy over time.

## 2. Current policy and unresolved project target
The Constitution currently distinguishes evaluation scope from supported metadata: Python 3.11–3.14.5 is an evaluation range; 3.12–3.14 is the proposed support line; Python 3.15 is evaluation-only. The project owner's target for this architecture is minimum 3.13 and later stable releases after validation. This is a documented conflict, not a resolved decision.

## 3. Required decision
Create an owner-approved ADR that defines:
- minimum supported Python version;
- supported stable-version window and promotion cadence;
- exact requires-python metadata range;
- CI matrix and supported OS/architecture combinations;
- dependency/native-extension compatibility criteria;
- deprecation and end-of-support policy;
- separate treatment of pre-release and free-threaded builds.

Until approval, all implementation metadata must remain consistent with the currently authoritative approved repository policy and must not claim the requested 3.13 target as settled.

## 4. Owner / consumers
Owner: 04-platform. Consumers: 02-configuration, CI, release engineering, dependency governance and all package owners.

## 5. Evidence requirements
For each supported tuple: clean install, dependency resolution, lint/type/tests, wheel and sdist build/install, platform integration, smoke tests, native-extension checks and recorded artifact provenance.

## 6. Error states
A missing or failing matrix cell prevents support promotion. Dependency incompatibility cannot be hidden by skipping tests, broad ignores, or widening version metadata.

## 7. Security and concurrency
Build inputs and dependencies require provenance review. Free-threaded builds remain experimental until the entire dependency graph is tested under the exact interpreter build.

## 8. Traceability
Constitution §§4, 5, 8–10, 19, 22–24, 26–30 and 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001.

## 9. Acceptance
PASS requires a signed/approved ADR, synchronized metadata and CI, plus successful full matrix evidence. Until then: OPEN / NOT PROVEN; release BLOCKED.

**Benchmark rubric:** CPython, uv, Ruff and pytest are used as relevant references for interpreter, environment, tooling and test-matrix practices; no ranking claim.
