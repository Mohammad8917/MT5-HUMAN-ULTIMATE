# Observe Terminal Use Case

- **Specification ID:** APP-UC-OBS-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate one bounded visual observation cycle of the approved MT5 terminal and return its observation result with provenance and uncertainty.

## Non-responsibilities
Does not discover processes/windows, capture pixels, run OCR, infer chart semantics, persist directly, authorize UI actions, or control trading. No hidden tick/history/depth/order-book or external data access.

## Ownership and consumers
Application owns sequencing. Presentation invokes the public request contract. Platform/terminal/observation provide target and capture contracts; persistence is accessed only through repository contracts. No private implementation imports.

## Preconditions and input
Validated immutable configuration; verified target identity; approved capture scope; bounded deadline and cancellation token. Typed request includes operation/correlation IDs, target reference or approved selection policy, capture intent/region, freshness requirement and sensitivity context. No arbitrary shell command, executable override, SQL or unrestricted path.

## Execution and output
Validate request; resolve target identity; request fresh capture; validate target binding, timestamp, geometry, integrity and freshness; invoke observation processing contract; preserve OCR engine/version/language and uncertainty; persist observation/evidence references where policy requires. Return typed outcome with target verdict, observation/evidence IDs, timestamps, lineage, quality/freshness, extracted fields and explicit status/confidence. Missing/conflicting symbol or timeframe remains UNKNOWN; never invent it.

## Errors and recovery
Classify ambiguous/unavailable target, access denied, capture timeout, stale/corrupt frame, invalid dimensions, OCR unavailable, processing/persistence failure, cancellation and deadline. Retry only explicitly idempotent stages after fresh target validation. No external-data fallback.

## Domain CAPs and contracts
CAP-OBS-001, CAP-OBS-002, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. Contracts: CT-WIN-001, CT-WIN-002, CT-WIN-003, CT-DATA-001 and observation-owned semantic/provenance contracts.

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