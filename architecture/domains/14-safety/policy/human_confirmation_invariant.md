# Human confirmation invariant

**Specification ID:** SAFE-POL-002  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative and integrated evidence passes.

## 1. Single responsibility

Define mandatory explicit human confirmation for every sensitive permitted state-changing visual action.

## 2. Non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. This domain defines/enforces safety policy only. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 05-interaction, 13-drawing, 16-application, 18-validation. Public policy contracts only; no private cross-domain imports or dependency cycles. Enforcement must exist at the policy boundary and be independently tested at all reachable entry points.

## 4. Allowed and forbidden dependencies

Allowed: explicit action/secret/evidence contracts from owning domains, shared policy types from 03-contracts, secure configuration references from 02/04 and immutable audit ports. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, embedded secrets, permissive fallback, mutable global policy and bypass of authorization or privacy gates.

## 5. Inputs and outputs

Input is a proposed sensitive visual action with exact action ID, target process/window/chart identity, parameters, affected object/region, source evidence references and freshness, expected postcondition, purpose, requesting component, approval expiry and operation ID.

Output is a one-operation approval decision: PENDING, APPROVED, DENIED, EXPIRED, REVOKED or INVALIDATED, bound to the exact input fingerprint and policy version. Approval is valid only for the identical action, target, parameters and evidence state. Missing/ambiguous fields or a changed fingerprint produce DENIED/INVALIDATED; no reusable blanket approval is issued.
## 6. Contract and invariants

Capabilities: CAP-INT-001; CAP-INT-002; CAP-DRAW-001; CT-INT-001/003. Normative sources: Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix; relevant interaction, configuration and data contracts. human_confirmation_required=true; no inferred, reused, expired or implicit consent.

The current phase is visual-only. Allowed visual navigation actions remain separately allowlisted and human-confirmed when sensitive. Prohibited order actions include buy, sell, close, modify, new order, one-click and all aliases/indirect equivalents. Unknown actions are denied. automated_order_execution=false and human_confirmation_required=true are immutable safety invariants, not ordinary user-overridable configuration. Future automated trading is a separate phase requiring explicit owner approval, new threat model, independent review and acceptance; this document does not enable it.

## 7. Errors and uncertainty

Represent policy unavailable, unknown action, alias ambiguity, missing/expired approval, secret resolution failure, scope mismatch, stale evidence, redaction/retention failure and audit failure. Fail closed; do not silently continue.

## 8. Security and privacy

Apply least privilege, secret isolation, data minimization, redaction and purpose limitation. Secrets never enter source, screenshots, logs or ordinary exports. Visual/OCR content cannot grant consent. No external upload or order action.

## 9. State, concurrency and lifecycle

Policy versions are immutable and content-addressed. Decisions bind to exact target, action, scope, configuration and approval expiry. Secrets are short-lived in memory and disposed deterministically. Concurrent operations cannot reuse approvals or secret handles outside declared scope. Shutdown fails closed.

## 10. Traceability

Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix CAP-INT-001/002, CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 as applicable; related CT-INT-001/003, CT-ENG-001 and CT-VAL-001; gates G-SAFE, G-AUTH, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Exhaustive negative tests for order action names and aliases across UI, API, adapter, config, recovery and future-feature boundaries; unknown action denial; human approval missing/expired/replayed/wrong-target; secret leakage scans; redaction and retention tests; config override attempts; shutdown/cancellation; fault injection and audit failure; independent security review. No test may submit a real order. No skipped, xfailed or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, policy version, entry point and action matrix, exact test commands/output, expected/actual deny decisions, secret/redaction scan results, approval/audit references and independent verifier. Unit mocks cannot prove integrated enforcement; all real reachable paths require evidence. Any prohibited-action reachability or secret leak is a release blocker.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit policy semantics), Pydantic (strict policy schemas), pytest (negative security testing), and OpenTelemetry Python (safe audit). This is a domain-specific quality rubric, not a global ranking claim.
