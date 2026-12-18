# Contract Conformance Validation

- **Specification ID:** VAL-CONTRACT-001
- **Owner:** 18-validation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define independent verification that producers, consumers, adapters and test doubles conform to their published typed/versioned contracts.

## Scope
Validate schema shape and semantics, required/optional fields, enum/version compatibility, immutability, error taxonomy, identity/provenance, timestamps, cancellation, lifecycle, idempotency and backward/forward compatibility as specified by each contract. Ensure producer and consumer use the same contract version and that adapter behavior matches the port.

## Test requirements
Positive examples, malformed payloads, missing/extra fields, unknown enum values, boundary values, serialization round-trips, schema evolution, compatibility matrix, producer-consumer integration, timeout/cancellation, duplicate/replay and classified errors. Fakes/mocks must pass the same contract suite but cannot substitute for real adapter conformance.

## Output
Contract conformance report maps each contract version and implementation to assertions, tests, exact commit, result and compatibility limitations. Breaking changes require approved version/deprecation/migration plan.

## CAP and contract traceability
CAP-QUAL-001, CAP-VAL-001; CT-VAL-001, CT-ENG-001 and the exact contract ID under test.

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