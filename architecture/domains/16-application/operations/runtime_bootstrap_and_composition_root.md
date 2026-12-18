# Runtime Bootstrap and Composition Root

- **Specification ID:** APP-BOOT-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the one approved application entry boundary that validates startup inputs and wires concrete implementations to approved contracts. It does not implement domain behavior.

## Bootstrap sequence
Load and validate immutable configuration; verify runtime/platform prerequisites; construct dependency graph in declared order; validate required adapters and capability dispositions; register lifecycle/event handlers; initialize components with bounded deadlines; run readiness checks; publish READY only after mandatory gates pass. On failure, stop admission, clean up initialized resources in reverse dependency order and report classified failure.

## Dependency rules
Concrete constructors/adapters are referenced only here or in explicitly approved composition modules. Domain/application services depend on contracts, not concrete adapters. No service locator, hidden singleton, import-time side effects, mutable global configuration or circular dependency.

## Security and lifecycle
Validate executable/path configuration and secrets references without logging secret values. Do not start MT5 or perform UI actions implicitly during bootstrap. No order action is wired. Shutdown is delegated to resource owners through lifecycle contracts.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CT-ENG-001, CTR-016 health status, CTR-032 resource lifecycle, CTR-033 runtime readiness and CTR-034 shutdown signal.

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