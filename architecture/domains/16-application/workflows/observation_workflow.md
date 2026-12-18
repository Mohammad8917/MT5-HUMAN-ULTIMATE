# Observation Workflow

- **Specification ID:** APP-WF-OBS-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the application-level state sequence for one visual observation cycle, including validation, evidence processing, persistence and safe stop behavior.

## Non-responsibilities
No process/window adapter, capture implementation, OCR algorithm, chart interpretation, database implementation, presentation rendering or UI action execution. Continuous monitoring requires a separate bounded lifecycle.

## Participants and state model
Application coordinates platform, terminal, observation and persistence contracts; each domain owns its semantics/resources. States: REQUESTED → VALIDATING → TARGET_RESOLVING → CAPTURING → VALIDATING_EVIDENCE → PROCESSING → PERSISTING → COMPLETED. Terminal alternatives: REJECTED, ABSTAINED, FAILED, CANCELLED, TIMED_OUT, UNKNOWN. Every transition records operation ID, time semantics, source/target state and reason. Terminal states are immutable; a retry creates a new operation ID.

## Workflow rules
Validate before side effects; resolve current target identity; capture bound to that target and geometry; validate integrity/dimensions/freshness/provenance; process only captured evidence; preserve OCR uncertainty; persist evidence and observation with explicit cross-resource consistency; return only after required commit/integrity confirmation. No fabricated observation or external data fallback.

## Retry, cancellation and recovery
Retry only explicitly idempotent stages after fresh target validation. Never reuse stale frames/coordinates after focus, target or geometry changes. Cancellation propagates and resources close through their owners. If a write may have committed, report UNKNOWN and reconcile by operation/evidence ID. Orphan artifacts follow persistence reconciliation; never delete ambiguous artifacts speculatively.

## Domain CAPs and contracts
CAP-OBS-001, CAP-OBS-002, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. Contracts: CT-WIN-001..003, CT-DATA-001 and observation/evidence/provenance contracts.

## Mandatory architectural invariants
- Application coordinates contracts; it never duplicates domain logic or imports another domain's private implementation.
- No MT5 Python API, MQL5 bridge, broker API, external market data, hidden tick/depth/history source, or order execution.
- automated_order_execution=false and human_confirmation_required=true remain immutable safety invariants.
- No buy/sell/close/modify/new_order/one_click action or alias is permitted. No trading recommendation.
- Unknown identity, stale evidence, failed authorization or unverified outcome stops dependent work. No silent success or speculative retry.
- All requests have explicit identity, correlation, deadline/cancellation and typed outcome. All resources have explicit owners and bounded lifecycle.
- No global mutable workflow state; immutable snapshots and request-scoped state only. Do not rely on the GIL for correctness.
- Sensitive screenshots/OCR/window data are minimized, access-controlled, redacted and retained only under approved policy.

## Traceability
- **41-item requirements:** Sections 17, 24 and 27 as applicable; Section 25 for persisted evidence/time; Section 35 for product boundaries; detailed Level 4 requirements remain governed by the advanced acceptance standard.
- **CAPs:** use only the verified identifiers listed below; CAP-OPS-001 and CAP-VAL-001 apply cross-cutting where lifecycle/independent evidence is relevant.
- **Contracts:** 03-contracts published typed request/result/event contracts, plus named domain contracts below. No new CT identifier is created by this specification.

## Required verification
Architecture import-direction and cycle checks; typed contract tests; negative and fault tests; cancellation/deadline and shutdown tests; unknown outcome handling; privacy/redaction checks; safety-denial tests; real adapter integration for any runtime claim.

## Acceptance evidence
Require exact commit, contract/schema versions, configuration, target environment, reproducible test commands and outputs, fault transcripts, evidence hashes and independent review. Mock-only evidence cannot prove target-runtime behavior.

## Benchmark rubric
Use relevant practices from Django, FastAPI, Pydantic, SQLAlchemy, pytest, CPython and OpenTelemetry Python only where applicable. These are review references, not a global ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.