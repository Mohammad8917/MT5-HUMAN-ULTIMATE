# Diagnostic and Support Workflow

- **Specification ID:** APP-OPS-SUPPORT-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define the controlled workflow for diagnosing an operational issue and preparing a minimal support report from approved, redacted diagnostic artifacts.

## Non-responsibilities
No unrestricted telemetry collection, remote access, secret extraction, evidence interpretation as trading signal, or automatic data export. Persistence owns artifact storage; security/privacy owns authorization and retention policy.

## Workflow
Receive incident ID and user-reported symptom; resolve relevant operation/component IDs; request only diagnostics permitted by policy; verify provenance and integrity; apply redaction/minimization; classify missing or uncertain evidence; assemble a bounded report; require explicit authorization before export; record export audit and retention disposition.

## Report contract
Report contains incident/operation IDs, affected capability, build/runtime/config fingerprints without secrets, classified failure, bounded timeline, redacted diagnostic references, known facts, uncertainty, attempted safe recovery and unresolved blockers. Do not state root cause unless evidence supports it.

## Security and privacy
No screenshot/OCR or account identifiers by default. Export is deny-by-default and separately authorized. No tokens, credentials, personal data or unrestricted paths. Retention and deletion follow approved policies.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-ENG-001, CT-DATA-001, diagnostic event and structured logging contracts.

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