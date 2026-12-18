# Execution Tracing and Correlation

- **Specification ID:** APP-OBS-TRACE-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define application propagation and lifecycle of trace/correlation context across one use case and its domain-contract calls. Trace SDK/exporter implementation belongs to observability infrastructure.

## Contract
A trace context carries trace ID, span ID, parent relation, operation ID, correlation ID, component identity, schema version and bounded baggage. IDs are validated; sensitive values and arbitrary user payloads are forbidden in baggage. Context propagation is explicit across async/task/thread boundaries and never relies on implicit mutable globals.

## Rules
Create one root span per application operation; child spans represent bounded contract calls; record start/end, outcome, error category and links to evidence IDs without embedding evidence payload. Distinguish wall-clock timestamps from monotonic duration. Missing context is created only at an approved entry boundary; malformed context is rejected or replaced with a new trace while retaining a classified diagnostic.

## Failure/privacy
Tracing failure must not change safety decisions or block fail-safe shutdown. Export is bounded, cancellable and redacted. No credentials, account identifiers, raw OCR or screenshot bytes in attributes.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CT-ENG-001 and CT-020 trace-context contract.

## Mandatory boundaries
Application coordinates published contracts only; it does not own low-level telemetry or adapters. No MT5 Python API, MQL5 bridge, external market data, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 09 (CI/packaging/release), 27 (operations/support), 17 (product/capability) and 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.
- **Contracts:** CT-ENG-001, CTR-020 (trace context), CTR-019 (telemetry record), and approved event envelope/versioning contracts CTR-005/006/007.

## Required verification
Schema and contract tests, malformed/untrusted event tests, redaction, bounded volume, concurrency, cancellation/shutdown, reproducible build/release evidence and architecture boundary checks.

## Acceptance evidence
Exact commit, runtime/configuration, tool/dependency versions, reproducible outputs, artifact hashes, redacted diagnostic samples and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, pytest, Ruff, uv and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.