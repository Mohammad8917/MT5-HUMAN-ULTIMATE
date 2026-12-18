# Deterministic Shutdown and Recovery

- **Specification ID:** APP-OPS-SHUTDOWN-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify application coordination of orderly shutdown: stop admission, signal cancellation, drain bounded work, collect final status and leave durable recovery information for resource owners.

## Non-responsibilities
No direct process termination policy, database close implementation, capture-device cleanup, OS window management or domain resource disposal. Each resource owner implements and reports its own cleanup contract.

## Shutdown sequence
Enter STOPPING atomically; reject new work; signal cancellation to active operations; stop event subscriptions and producers; await bounded completion; request resource owners to close in dependency-safe order; persist operation outcomes/checkpoints through contracts; classify unresolved work as UNKNOWN; publish STOPPED only after required cleanup reports. If deadline expires, report DEGRADED/FAILED with exact outstanding resources.

## Safety invariants
No new UI interaction during shutdown. If an action may have occurred, preserve UNKNOWN and require recovery review. Do not automatically replay. No prohibited order action. Sensitive data and temporary artifacts follow approved cleanup/retention policy; ambiguous evidence is preserved for reconciliation.

## Concurrency and failure
Shutdown request is idempotent. Concurrent shutdown calls share one lifecycle result. Cleanup failures are aggregated without masking original failure. Resource cleanup is bounded and observable; no unbounded wait or silent swallow.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-ENG-001, CT-DATA-001 and resource lifecycle/shutdown contracts from 03-contracts.

## Mandatory boundaries
Application coordinates published contracts only; it does not own platform, domain, safety, persistence or presentation internals. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. buy/sell/close/modify/new_order/one_click and aliases remain forbidden. Unknown state fails closed. Requests, deadlines, cancellation, correlation, resource ownership and cleanup are explicit. No global mutable state or GIL-based safety assumption. Sensitive screenshots/OCR/window data are minimized and redacted.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product/capability), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 where applicable; named capability IDs below are grounded in the acceptance matrix.
- **Contracts:** CT-ENG-001 and approved health/diagnostic/lifecycle contracts from 03-contracts. No unapproved contract ID is invented.

## Required verification
State/contract tests, failure injection, timeout/cancellation/shutdown, redaction/privacy, bounded resource behavior, architecture boundary checks, and real target-adapter tests for runtime claims.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible commands/results, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove installed target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest, OpenTelemetry Python and uv; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.