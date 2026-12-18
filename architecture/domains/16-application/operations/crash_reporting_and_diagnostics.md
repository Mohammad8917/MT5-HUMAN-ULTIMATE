# Crash Reporting and Diagnostics

- **Specification ID:** APP-OPS-CRASH-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify application-level capture, correlation and classification of crash/fatal-failure diagnostics from component-owned reports, without owning low-level crash artifact storage.

## Non-responsibilities
No crash handler implementation, OS dump collection, evidence blob storage, secret retrieval, automatic restart or root-cause inference beyond available evidence. Persistence owns durable artifacts; platform owns OS/process details.

## Required diagnostic envelope
Include incident ID, operation/correlation IDs, process/build/runtime identity, component and lifecycle state, classified failure, bounded stack/context references, timestamp semantics, configuration fingerprint excluding secrets, evidence/artifact references and redaction status. Do not include raw credentials, tokens, full screenshots or unbounded memory dumps by default.

## Workflow
Collect only permitted diagnostic metadata; redact before persistence/export; attach provenance and integrity references; classify whether restart/recovery is safe or requires human review; report missing evidence explicitly. Crash reporting must not block fail-safe shutdown.

## Privacy and security
Least-privilege collection, data minimization, access audit, retention and deletion policy are mandatory. Diagnostic export requires separate authorization. Treat crash payloads as sensitive and untrusted.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-ENG-001, CT-DATA-001 and diagnostic-event/structured-log contracts from 03-contracts.

## Mandatory boundaries
Application coordinates published contracts only; it does not own platform, domain, safety, persistence or presentation internals. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. buy/sell/close/modify/new_order/one_click and aliases remain forbidden. Unknown state fails closed. Requests, deadlines, cancellation, correlation, resource ownership and cleanup are explicit. No global mutable state or GIL-based safety assumption. Sensitive screenshots/OCR/window data are minimized and redacted.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product/capability), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 where applicable; named capability IDs below are grounded in the acceptance matrix.
- **Contracts:** CT-ENG-001, CTR-015 (diagnostic event), CTR-031 (runtime failure report), CTR-018 (structured log event), CTR-020 (trace context) and CT-DATA-001 for durable artifact references.

## Required verification
State/contract tests, failure injection, timeout/cancellation/shutdown, redaction/privacy, bounded resource behavior, architecture boundary checks, and real target-adapter tests for runtime claims.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible commands/results, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove installed target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest, OpenTelemetry Python and uv; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.