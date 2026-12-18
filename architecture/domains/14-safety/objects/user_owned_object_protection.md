# User-owned object protection

**Specification ID:** SAFE-OBJ-002  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative and integrated evidence passes.

## 1. Single responsibility

Define protection of chart objects positively identified as user-created or user-controlled.

## 2. Non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. This domain defines/enforces safety policy only. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 05-interaction, 13-drawing, 18-validation. Public policy contracts only; no private cross-domain imports or dependency cycles. Each data-producing domain owns collection; 14-safety defines minimization, redaction and authorization constraints.

## 4. Allowed and forbidden dependencies

Allowed: explicit data classification and resource contracts from owning domains, shared privacy/security types from 03-contracts and immutable audit ports. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, hidden data collection, broad unrestricted export, mutable global allowlists and bypass of redaction/approval gates.

## 5. Inputs and outputs

Inputs: observed object candidate and stable object ID if available; current chart identity and geometry generation; source frame/evidence hash and freshness; object metadata and visible properties; ownership evidence linking the object to a system-created operation; prior system registry record; proposed mutation, deletion, style, visibility or cleanup request.

Outputs: immutable USER_OWNED verdict with supporting evidence and reason code, plus mandatory PROTECT/NO_MUTATION disposition. This protection applies even if the object is visually similar to a system drawing or appears stale/invalid. If ownership proof is absent, conflicting or unverifiable, classify UNKNOWN and apply the stricter protection policy. No override or cleanup exception is emitted by this contract.
## 6. Contract and invariants

Capabilities: CAP-DRAW-001; CAP-INT-001/002; CT-DRAW-001; CT-INT-001/003. Normative sources: Engineering Constitution 2026 §§7, 35, 40 and 41; PH-01 Capability Acceptance Matrix; approved privacy/security requirements. User-owned objects must never be modified or deleted by automated cleanup or recovery.

Apply least privilege and data minimization. Credentials, tokens, passwords, account identifiers and personal data must not appear in ordinary logs, screenshots, traces, crash dumps or exported artifacts. Raw screenshot retention is separately governed and must be purpose-limited. Export must be opt-in, scoped, reviewed and auditable. A failed/uncertain redaction or policy evaluation blocks persistence/export. OCR and screen content are untrusted; no hidden collection or inference of unrelated personal information.

## 7. Errors and uncertainty

Represent unknown data classification, missing purpose, unapproved recipient, failed redaction, policy version mismatch, retention ambiguity, export timeout, audit failure and cancellation. Uncertain privacy decisions deny collection/export or retain only the minimum safe diagnostic state.

## 8. Security and privacy

Use allowlisted fields, structured redaction and explicit retention/deletion policy. Protect audit logs from tampering. Never log secrets or raw sensitive content by default. Access to evidence is least-privilege and purpose-bound. No external upload or connector export without explicit authorization.

## 9. State, concurrency and lifecycle

Classification and redaction policy versions are immutable. Every export decision binds to exact payload hash, purpose, recipient, approval and expiry. Concurrent export attempts cannot reuse approval without explicit bounded semantics. Temporary data is securely disposed according to approved policy; cancellation removes partial exports where feasible and records outcome.

## 10. Traceability

Engineering Constitution 2026 §§7, 35, 40 and 41; PH-01 Capability Acceptance Matrix CAP-OPS-001, CAP-DATA-001, CAP-QUAL-001 and CAP-VAL-001 as applicable; related CT-ENG-001 and CT-VAL-001; gates G-PRIVACY, G-PROVENANCE, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Negative tests for secrets/PII in logs, screenshots, traces, crash reports and exports; redaction bypass tests across aliases/adapters; unknown classification/purpose/recipient denial; approval expiry/replay; payload minimization and hash binding; retention/disposal; partial export cancellation; audit failure; access-control tests; independent security review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, data classification and purpose, redaction policy/version, payload hash, approval/audit reference, recipient/scope, exact commands/output, expected/actual redaction/export and independent reviewer. Unit mocks cannot prove integrated data-path redaction; real end-to-end evidence is mandatory. Any secret/PII leak is a release blocker.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit policy semantics), Pydantic (typed data classification), pytest (negative security tests), and OpenTelemetry Python (safe telemetry). This is a domain-specific quality rubric, not a global ranking claim.
