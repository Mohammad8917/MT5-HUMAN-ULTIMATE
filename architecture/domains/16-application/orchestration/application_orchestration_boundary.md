# Application Orchestration Boundary

- **Specification ID:** APP-ORCH-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Coordinate approved application use cases and workflows: validate typed requests, invoke domain-owned contracts in declared order, propagate cancellation/deadlines, and return explicit outcomes.

## Non-responsibilities
No market/chart interpretation, OCR, capture, process/window discovery, drawing geometry, safety-policy authoring, persistence implementation, UI rendering, vendor adapter ownership, or trading decisions.

## Ownership and dependency boundary
Application owns orchestration. Presentation is an allowed caller through public use-case contracts. Collaborators are foundation/contracts/configuration/platform/interaction/observation/terminal/chart/intelligence/drawing/safety/persistence/validation through published contracts only. Concrete adapters are wired only at composition root. Domain internals, DB tables, OS APIs, OCR libraries and UI toolkit internals are forbidden dependencies.

## Request/result contract
Requests are typed immutable values containing operation and correlation IDs, caller context, validated configuration snapshot, explicit target/evidence references, deadline and cancellation token. Results distinguish SUCCESS, REJECTED, FAILED, CANCELLED, TIMED_OUT, UNKNOWN and ABSTAIN, with causal category, evidence references and safe next-state information. Missing response is never success.

## Orchestration rules
Validate before side effects; verify target identity and evidence freshness before dependent work; preserve domain semantic ownership; require safety authorization for sensitive permitted UI actions; require fresh post-action observation and explicit postconditions; stop on UNKNOWN; persist via repository ports. No workflow makes order actions reachable.

## Failure and compensation
Each step declares preconditions, side effects, idempotency, timeout and failure disposition. UI actions cannot be rolled back by DB transactions. If an action may have occurred but verification is absent, record UNKNOWN and stop; do not replay automatically.

## State, lifecycle and security
Request-scoped state only. Explicit resource ownership, bounded concurrency and deterministic cleanup. Treat UI/OCR inputs as untrusted; redact sensitive logs; never turn visual text into commands or consent.

## Domain-specific CAP traceability
CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-VAL-001. Use-case-specific capabilities remain owned by their domains. Contracts: CT-ENG-001 and applicable published command/query/result and domain contracts.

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