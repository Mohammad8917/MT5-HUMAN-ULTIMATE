# Diagnostic Bundle Assembly

- **Specification ID:** APP-OPS-BUNDLE-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Specify assembly of a bounded, privacy-reviewed diagnostic bundle from existing approved artifact references. It does not collect unrestricted raw data or authorize export.

## Input and output
Inputs: incident/operation IDs, allowed artifact references, sensitivity classifications, retention/export policy and authorization reference if export is requested. Output: manifest with bundle ID, included/excluded artifact IDs, source hashes, redaction transformations, schema/version, byte totals, creation time, integrity digest and access/export disposition.

## Assembly rules
Resolve references through repository contracts; verify hashes and provenance; include only requested and policy-permitted artifacts; redact before packaging; preserve original-to-redacted lineage; enforce configured size/count/time bounds; write bundle atomically through persistence contract. Missing/corrupt items are listed as unavailable, not silently omitted. Bundle creation does not imply export permission.

## Security
Exclude credentials, tokens, raw account identifiers and unnecessary screenshots/OCR. Prevent path traversal, archive bombs, symlink escape and metadata injection. Export requires separate explicit authorization and audit.

## CAP and contract traceability
CAP-OPS-001, CAP-DATA-001, CAP-VAL-001; CT-DATA-001 and diagnostic/evidence reference contracts.

## Mandatory boundaries
Application coordinates published contracts only; resource owners retain implementation and cleanup. No MT5 Python API, MQL5 bridge, external market data, hidden history/depth, order execution or trading recommendation. automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and aliases remain unreachable. Unknown state fails closed. Bounded resources, explicit lifecycle/cancellation/correlation, immutable snapshots and privacy minimization are required.

## Traceability
- **41-item requirements:** Sections 27 (operations/support), 17 (product), 25 (evidence/time), 35 (product boundaries), as applicable.
- **CAPs:** CAP-OPS-001, CAP-DATA-001 and CAP-VAL-001 where applicable.
- **Contracts:** CT-ENG-001, CT-DATA-001 and approved lifecycle/diagnostic contracts in 03-contracts.

## Required verification
State-machine and contract tests; concurrent start/stop; cancellation, timeout, crash and restart injection; resource leak checks; redaction/privacy; adapter integration.

## Acceptance evidence
Exact commit, runtime/configuration, dependency versions, reproducible test outputs, fault transcripts, redacted artifacts and independent review. Mock-only results do not prove target behavior.

## Benchmark rubric
Relevant practices from CPython, Django, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.