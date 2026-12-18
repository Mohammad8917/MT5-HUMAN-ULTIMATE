# Automated order execution invariant

**Specification ID:** SAFE-POL-001  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative and integrated evidence passes.

## 1. Single responsibility

Define the immutable current-phase prohibition on automated order execution across all product layers and aliases.

## 2. Non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. This domain defines/enforces safety policy only. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 02-configuration, 05-interaction, 16-application, 18-validation. Public policy contracts only; no private cross-domain imports or dependency cycles. Enforcement must exist at the policy boundary and be independently tested at all reachable entry points.

## 4. Allowed and forbidden dependencies

Allowed: explicit action/secret/evidence contracts from owning domains, shared policy types from 03-contracts, secure configuration references from 02/04 and immutable audit ports. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, embedded secrets, permissive fallback, mutable global policy and bypass of authorization or privacy gates.

## 5. Inputs and outputs

Inputs are any command, UI intent, adapter request, configuration value, shortcut, alias, macro or indirect operation that could cause an order/account/position mutation; include source component, normalized action identity, target and execution path. The policy evaluator must inspect the canonical semantic action after alias resolution and before any side effect.

Output for every order-execution or account/position mutation request is an immutable DENY decision with stable reason code, policy version and audit reference. No ALLOW output exists for the current phase. A request that cannot be classified is DENY_UNKNOWN_ACTION. This invariant is not user-configurable.
## 6. Contract and invariants

Capabilities: CAP-INT-001; CAP-QUAL-001; CAP-VAL-001; CT-INT-001; CT-VAL-001. Normative sources: Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix; relevant interaction, configuration and data contracts. automated_order_execution=false is non-overridable; no UI/API/adapter/alias path may reach order submission.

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
