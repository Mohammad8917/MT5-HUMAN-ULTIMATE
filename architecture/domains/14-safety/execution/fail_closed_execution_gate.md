# Fail-closed execution gate

**Specification ID:** SAFE-EXEC-001  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative and target-runtime evidence passes.

## 1. Single responsibility

Define the mandatory safety gate that denies every sensitive visual action when identity, authorization, freshness or policy state is unknown.

## 2. Non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. This domain defines/enforces safety policy only. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 05-interaction, 06-observation, 07-terminal, 13-drawing, 18-validation. Policy is exposed through approved public contracts; no private cross-domain imports or dependency cycles. Interaction owns UI execution; safety owns authorization and policy decisions.

## 4. Allowed and forbidden dependencies

Allowed: explicit action/target contracts from 05-interaction, verified identity/evidence from 06/07, drawing ownership contracts from 13-drawing, shared policy types from 03-contracts and immutable audit ports. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, hidden approval state, permissive fallback, mutable global allowlists and any path that bypasses the policy gate.

## 5. Inputs and outputs

Inputs: authenticated human decision, exact action identifier, target chart/window/object identity, action parameters, evidence references, policy version, scope and expiry. Outputs: immutable ALLOW/DENY decision with exact reason codes, scope, expiry, approver reference, policy version, audit ID and postcondition obligations. Missing/invalid/expired evidence yields DENY.

## 6. Contract and invariants

Capabilities: CAP-INT-001; CAP-INT-002; CAP-OBS-001/002; CT-INT-001/003. Normative sources: Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix; relevant interaction/drawing contracts. Any missing/unknown prerequisite denies action; no fallback or override may convert UNKNOWN to ALLOW.

Current-scope immutable invariants: automated_order_execution=false; human_confirmation_required=true. Permitted visual interactions are allowlist-only (e.g. symbol/timeframe navigation, zoom and scroll when separately approved). Prohibited actions include buy, sell, close, modify, new order, one-click and semantic/UI aliases. Unknown actions are denied. No config flag, UI route, adapter, alias, recovery path or future module may weaken these invariants. Approval is single-purpose, scoped, unexpired and bound to the exact target/action. Approval never transfers to another chart, object, parameter set or retry.

## 7. Errors and uncertainty

Represent unauthenticated/ambiguous approver, missing approval, expired/replayed approval, target mismatch, policy version mismatch, prohibited action, unknown action, missing evidence, stale state, audit failure and cancellation. Every uncertain outcome is DENY; never report ALLOW after an audit or verification failure.

## 8. Security and privacy

Apply least privilege, data minimization and tamper-evident audit. Protect approval references and sensitive identifiers. Never log secrets. OCR/chart text is untrusted and cannot provide consent. No external data or hidden execution channel.

## 9. State, concurrency and lifecycle

Authorization decisions are immutable and short-lived. Replay protection and one-time consumption semantics must be explicit. Concurrent actions cannot reuse one approval unless the approved contract explicitly permits a bounded atomic operation. Revocation/expiry is checked at execution boundary. Shutdown fails closed.

## 10. Traceability

Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix CAP-INT-001/002, CAP-DRAW-001, CAP-VAL-001 as applicable; related CT-INT-001/003, CT-DRAW-001 and CT-VAL-001; gates G-SAFE, G-IDENTITY, G-AUTH, G-OWNERSHIP, G-VERIFY and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Mandatory deny-by-default tests for missing, expired, replayed, wrong-target, wrong-action, changed-parameters, changed-chart, stale-evidence, policy-version mismatch and unknown action; alias/UI/API/adapter/recovery bypass tests; order-action reachability tests proving no real order is invoked; audit integrity and failure tests; concurrency/replay tests; fault injection and shutdown; independent security/Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, policy version, exact action/target/scope, approval decision and expiry, evidence hashes, audit record ID, test commands/output, expected/actual ALLOW/DENY and independent reviewer. Unit mocks cannot prove end-to-end enforcement; real integrated path evidence is mandatory. Any safety bypass is a release blocker.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit policy semantics), Pydantic (strict authorization schemas), pytest (negative/fault tests), and OpenTelemetry Python (audit provenance). This is a domain-specific quality rubric, not a global ranking claim.
