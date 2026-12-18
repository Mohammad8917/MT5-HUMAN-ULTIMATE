# Architecture Rule Enforcement

- **Specification ID:** VAL-ARCH-001
- **Owner:** 18-validation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify independent verification that repository structure, module ownership, dependency direction and forbidden-boundary rules match the approved architecture.

## Rules under test
Single responsibility and explicit non-responsibilities; allowed/forbidden consumers; inward dependency direction; no cycles; domain independence from OS/UI/DB/vendor adapters; concrete wiring only at composition root; no direct persistence bypass; no hidden global mutable state; no prohibited MT5 API/MQL5 bridge or external market-data dependency; no order-execution path.

## Enforcement evidence
Use static dependency/import inventory, package graph, cycle detection, source scans for forbidden imports/symbols, direct-SQL/filesystem boundary checks, architecture tests and review of dynamic/import/plugin escape paths. Scans must have reviewed false-positive handling; suppressions require owner, reason and expiry. A passing static scan does not prove runtime safety.

## Failure behavior
Any forbidden dependency, cycle, unowned module, bypass path or unexplained suppression is FAIL or OPEN according to evidence; it blocks dependent acceptance. Do not modify production code during independent evaluation.

## CAP and contract traceability
CAP-QUAL-001, CAP-VAL-001; CT-ENG-001 and approved architecture ownership/dependency records.

## Independence and product boundaries
Validation evaluates evidence; it does not own production implementation, rewrite code to make a test pass, approve its own evidence, or weaken requirements. It must not use MT5 Python API, MQL5 bridge, external market data or order execution. automated_order_execution=false and human_confirmation_required=true remain mandatory; prohibited order actions and aliases must be shown unreachable. No trading recommendation.

## Dependency and evidence rules
Consume immutable source/commit/build/configuration/test/evidence references through approved contracts. Do not import production internals to manipulate state or bypass public boundaries. Every verdict is scoped to what the evidence actually exercises. Mocks prove only their layer; target-runtime claims require real target evidence. Missing or stale evidence is NOT PROVEN, unavailable prerequisite is BLOCKED, incomplete acceptance definition is OPEN.

## Traceability
- **Normative:** Engineering Constitution Sections 10, 12, 28, 29 and 40; PH-01 Capability Acceptance Matrix.
- **CAPs:** CAP-VAL-001 and CAP-QUAL-001; other CAPs are evaluated by their named owners.
- **Contracts:** CT-VAL-001 and CT-ENG-001, plus the specific contract under evaluation.

## Required verification
Independent reproduction, negative/fault tests, exact commit/build/environment binding, evidence integrity, traceability, privacy and safety checks.

## Acceptance evidence
A report must include requirement/CAP ID, exact commit/build/config/dependency lock/test version, target environment, preconditions, fixture/evidence identity, procedure, expected/actual result, artifact location/hash/time, evidence layer and independent verifier.

## Benchmark rubric
Review practices from pytest, CPython, Ruff, uv, Pydantic and OpenTelemetry Python where relevant. These are review references, not a ranking claim.

**Final disposition:** Specification only. Validation implementation and acceptance are NOT PROVEN; release remains BLOCKED.