# Cross-cutting Infrastructure Ownership

**Status:** Architecture allocation only — NOT IMPLEMENTED.

This directory is an architecture index, not a seventeenth product domain or a runtime package. Infrastructure responsibilities remain allocated to the existing 16 domains. No implementation, platform support, health guarantee, or operational acceptance is implied by these placeholders.

## Ownership

- `03-contracts`: stable, versioned contracts for telemetry records, health status, and resource lifecycle boundaries. It owns contract semantics, not concrete logging, metrics, tracing, or resource managers.
- `04-platform`: platform/runtime adapters and bounded worker, task, process, and resource mechanics. It owns concrete platform-facing lifecycle and resource controls, not application workflow or domain policy.
- `16-application`: application bootstrap/composition, readiness orchestration, operational workflows, and application-level diagnostics coordination. It must not absorb platform adapter implementations or domain rules.
- `15-persistence`: durable storage, retention, integrity, backup, and recovery of approved diagnostic/evidence records. It does not own telemetry generation or operational decisions.
- `06-observation`: visual MT5 observation, capture/OCR provenance, and observation-stream health only; it is not the owner of application observability.
- `14-safety`: authorization, fail-closed behavior, privacy/redaction constraints, and prohibited-action enforcement remain authoritative across all infrastructure paths.

## Required infrastructure capabilities

The linked domain files are intended to specify structured logs, metrics, tracing/correlation, health/readiness, runtime bootstrap, worker/task lifecycle, resource budgets/leak detection, dependency health/failure isolation, timeout/cancellation, crash diagnostics, deterministic shutdown, and recovery boundaries.

## Dependency rules

1. Contracts are defined before adapters consume them.
2. Application orchestration depends on contracts/ports, never concrete platform adapters.
3. Platform adapters implement approved boundaries and do not import application internals.
4. Persistence is accessed through approved repository contracts; telemetry must be redacted before durable storage.
5. Every runtime resource has one owner, bounded lifetime, cancellation path, and deterministic release path.
6. Unknown health or execution state is not success; safety-critical uncertainty fails closed.
7. No infrastructure path may invoke MT5 Python API, MQL5 bridge, order entry, or prohibited trading actions.
8. No new top-level product domain is created by this allocation. Any future ownership change requires an ADR and synchronized updates to the normative architecture documents.

## Acceptance boundary

All files under the linked domain paths are initially empty design placeholders. Their requirements, contracts, failure semantics, threat analysis, tests, and evidence must be authored and reviewed before implementation. This index does not claim complete infrastructure coverage or runtime readiness.
