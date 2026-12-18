# Capability Acceptance Evaluation

- **Specification ID:** VAL-CAP-001
- **Owner:** 18-validation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the independent evaluation process and verdict assignment for one capability against its approved acceptance assertions.

## Inputs
Approved requirement/CAP ID, owner and scope; versioned acceptance criteria; exact source commit/build/configuration/dependency lock; test version; target environment/build; preconditions; fixtures/evidence hashes; test procedure; expected assertions and authorized verifier.

## Evaluation rules
Evaluate each mandatory assertion separately. Distinguish unit, contract, adapter, integration, system/target-runtime and independent acceptance evidence. Lower-layer PASS never implies a higher-layer PASS. Negative tests must prove denial/abstention, not merely an exception. Fault tests cover relevant timeout, cancellation, stale data, malformed input, dependency loss, partial completion and recovery.

## Verdict vocabulary
PASS only when all mandatory assertions for declared scope pass with reproducible inspectable evidence. FAIL when an executed mandatory assertion fails. BLOCKED when prerequisite/target/permission is unavailable. OPEN when criteria or definitions are incomplete. NOT PROVEN when evidence is absent, stale, mismatched, non-reproducible or insufficient. NOT APPLICABLE requires written scope rationale and owner approval. DEFERRED is a later approved phase and never current PASS.

## Output
Immutable capability evaluation report with assertion-level verdicts, evidence references, environment, limitations, residual risks, verifier and exact tested commit. No aggregate percentage can mask a non-PASS assertion.

## CAP and contract traceability
CAP-VAL-001; CT-VAL-001 and the evaluated capability's approved contract.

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