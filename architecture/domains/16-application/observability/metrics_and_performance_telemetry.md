# Metrics and Performance Telemetry

- **Specification ID:** APP-OBS-METRICS-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify application-level selection and aggregation of bounded operational metrics from component-owned instruments. It does not define low-level instrumentation or performance acceptance thresholds.

## Metric contract
Each metric declares name, unit, type, owner, scope, aggregation, cardinality budget, collection interval and privacy classification. Distinguish counters, gauges and histograms. Duration uses monotonic measurement; persisted event times use UTC. High-cardinality IDs, raw symbol/account values and arbitrary labels are forbidden.

## Rules
Report capture/observation/workflow duration, queue/backpressure, failure classes, resource pressure and lifecycle outcomes only when the producer contract defines them. Missing data is missing, not zero. Sampling/aggregation must not hide safety failures. Performance budgets remain OPEN until target workload/hardware and measurement protocol are approved.

## Failure/privacy
Metrics collection is bounded and non-blocking where possible. Export requires approved endpoint/configuration and redaction. Telemetry outage must not bypass or alter safety gates.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CTR-017 metric measurement and CT-ENG-001.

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