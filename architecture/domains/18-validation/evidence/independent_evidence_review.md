# Independent Evidence Review

- **Specification ID:** VAL-EVIDENCE-001
- **Owner:** 18-validation
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define independent review of evidence provenance, integrity, reproducibility, scope and sufficiency before a capability or release verdict is accepted.

## Evidence integrity
Verify artifact existence, digest, timestamp semantics, source identity, commit/build/configuration binding, fixture identity, target environment, responsible verifier and evidence layer. Detect missing, modified, duplicated, stale, mismatched or untraceable artifacts. Preserve original evidence and record any redaction/transformation as a linked derived artifact.

## Sufficiency and limits
Evidence must exercise the exact claim. Mock screenshots do not prove MT5 runtime. Green CI does not prove OS/UI behavior. A static architecture check does not prove runtime safety. A screenshot without source identity, freshness and provenance is insufficient for a target claim. Contradictions and limitations remain explicit.

## Privacy and independence
Reviewers receive least-privilege access. Sensitive evidence is redacted/minimized; no unnecessary OCR/account content is copied into reports. Evidence producer cannot self-approve a high-risk acceptance claim without independent review.

## Output
Evidence review report with artifact ID/hash, source/commit, verification procedure, result, scope supported, unsupported extrapolations, privacy disposition and reviewer identity.

## CAP and contract traceability
CAP-VAL-001, CAP-DATA-001 and CAP-OPS-001 as relevant; CT-VAL-001, CT-DATA-001 and provenance/evidence-reference contracts.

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