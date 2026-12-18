# Quality Gate Enforcement

- **Specification ID:** VAL-GATE-001
- **Owner:** 18-validation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify independent verification and enforcement of mandatory quality gates for changes and release checkpoints.

## Gate categories
Reproducible lockfile installation; Ruff lint/format; strict type checking; unit/property/contract/integration tests; architecture/dependency rules; safety/security/privacy tests; dependency/secret scanning; coverage/branch reports; wheel/sdist build and clean install smoke tests; supported Python/OS matrix; Windows/MT5 target evidence where required; artifact provenance and independent review.

## Gate semantics
Mandatory gate failure is red. Missing result is NOT PROVEN; unavailable runner/target is BLOCKED; incomplete criteria is OPEN. Skip/xfail/disable/filter/suppression cannot silently turn a gate green. Intentional exclusion requires visible scope, reason, owner, expiry and approval. No continue-on-error or conditional bypass for mandatory gates. No coverage percentage or aggregate score substitutes for behavior/invariant evidence.

## Enforcement and output
Produce a commit-bound gate report with command/tool versions, exact run IDs, test counts and skip reasons, artifact hashes, environment and result per gate. Block readiness when any mandatory gate is non-PASS. Validation reports the blocker; it does not change CI policy or merge/release on behalf of the owner.

## CAP and contract traceability
CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001; CT-VAL-001 and CT-ENG-001.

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