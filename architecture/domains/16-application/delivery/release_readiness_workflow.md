# Release Readiness Workflow

- **Specification ID:** APP-DELIVERY-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define application-level orchestration of release-readiness evidence and blocker aggregation. It does not approve a release, change CI policy, sign artifacts or replace independent validation.

## Inputs and checks
Collect exact source commit, version/configuration, lockfile, Python/platform matrix, lint/format/type checks, tests by layer, architecture boundaries, security/dependency scans, build/install smoke tests, SBOM/provenance where required, target-runtime evidence and open risk register. Each result must identify scope, environment, timestamp, artifact hash and responsible verifier.

## Verdict rules
Use normative verdicts PASS, FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED. Mandatory gate missing or NOT PROVEN blocks release. A green CI job does not prove target MT5 behavior. Percentages and aggregate scores cannot turn a failed/open/deferred gate into PASS. Independent validation remains separate from implementation ownership.

## Output
Immutable release-readiness report with commit identity, gate-by-gate result, evidence references, exceptions approved by owner, blockers and recommendation to hold/release for authorized decision. No automatic release or merge.

## CAP and contract traceability
CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001; CT-VAL-001, CT-ENG-001 and normative CAP acceptance matrix.

## Mandatory boundaries
Application coordinates published contracts only; it does not own low-level telemetry or adapters. No MT5 Python API, MQL5 bridge, external market data, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 09 (CI/packaging/release), 27 (operations/support), 17 (product/capability) and 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.
- **Contracts:** CT-ENG-001 and approved logging/metrics/trace/lifecycle contracts in 03-contracts.

## Required verification
Schema and contract tests, malformed/untrusted event tests, redaction, bounded volume, concurrency, cancellation/shutdown, reproducible build/release evidence and architecture boundary checks.

## Acceptance evidence
Exact commit, runtime/configuration, tool/dependency versions, reproducible outputs, artifact hashes, redacted diagnostic samples and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, pytest, Ruff, uv and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.