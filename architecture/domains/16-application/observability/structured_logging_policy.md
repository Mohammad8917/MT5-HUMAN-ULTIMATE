# Structured Logging Policy

- **Specification ID:** APP-OBS-LOG-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define application-level event selection, context and redaction rules for structured operational logs. Logger/provider implementation is owned by observability infrastructure.

## Event schema
Logs use versioned structured events with timestamp kind, severity, component, operation/correlation IDs, event code, outcome, classified error and approved bounded attributes. Free-form text is supplementary and cannot replace machine-readable fields.

## Rules
Log state transitions, policy denials, lifecycle failures and material workflow outcomes. Never log passwords, tokens, secrets, full screenshot/OCR payloads, raw account identifiers or unrestricted paths. Error chains are sanitized. Avoid duplicate logging at every layer; one owner records the event and callers add context only when meaningful. No silent swallowing of errors.

## Security and operations
Log storage/export access follows least privilege, retention, integrity and deletion policy. Rate-limit repeated faults without hiding first/last occurrence or aggregate counts. Logging failure must not make an unsafe action permissible.

## CAP and contract traceability
CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001; CTR-018 structured log event, CT-ENG-001 and privacy/redaction contracts.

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