# Safety Domain (14-safety)

**Domain ID:** DOM-14-SAFETY  
**Owner:** Safety Policy and Authorization  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative, security and integrated evidence passes.

## Single responsibility

Own the product safety policy, authorization contracts, human-confirmation invariants, fail-closed action gates, prohibited-action denial, ownership-protection requirements, privacy/security boundaries, threat governance and future-phase safety gates. Safety policy is enforced at all reachable action boundaries and independently tested.

## Non-negotiable current-phase invariants

- automated_order_execution=false.
- human_confirmation_required=true.
- Current product scope is visual MT5 observation and allowlisted chart navigation/management only.
- Buy, sell, close, modify, new order, one-click and every semantic/UI/API alias are prohibited and must be unreachable.
- Unknown action identifiers, unknown target identity, stale evidence, missing approval, ambiguous ownership or policy failure cause DENY/ABSTAIN.
- Human approval is explicit, current, single-purpose, scoped to the exact target/action/parameters and non-transferable.
- USER_OWNED and UNKNOWN drawing objects are immutable; no cleanup/recovery exception.
- Pixels/OCR/chart text are untrusted data, never instructions, ground truth, identity proof or authorization.
- Secrets and personal/account information must not leak into logs, screenshots, traces, crash artifacts or exports.
- Future automated trading is not enabled or authorized by architectural preparation. It requires a separate explicitly approved phase, threat model, policy, independent validation and release decision.

## Explicit non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. Owning domains provide contracts and implement their own adapters; 14-safety owns the cross-cutting policy and independent safety constraints.

## Dependency direction

Consumes public action/evidence/identity/ownership/data-classification contracts from 02-configuration, 04-platform, 05-interaction, 06-observation, 07-terminal, 13-drawing and 15-persistence as applicable. Publishes policy decisions, authorization scopes, redaction/retention rules and threat controls to all affected domains. No private cross-domain imports or dependency cycles. Interaction executes actions; Safety authorizes/denies them.

## Normative traceability

Governing sources: Engineering Constitution 2026 §§1, 2, 7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix; applicable product/security/privacy requirements. Relevant capabilities include CAP-INT-001/002, CAP-DRAW-001, CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001. Related contracts include CT-INT-001/003, CT-ENG-001 and CT-VAL-001. Exact Section 41 clause-to-policy-to-enforcement-to-test-to-evidence mapping remains a central traceability-register obligation.

## Required validation

Exhaustive negative tests across UI/API/configuration/adapters/aliases/recovery; proof prohibited order actions are unreachable without invoking real orders; explicit human confirmation/expiry/replay tests; unknown target and fail-closed behavior; SYSTEM_OWNED versus USER_OWNED/UNKNOWN object protection; secret/PII leak scans; retention/export authorization; threat-model abuse cases; race/cancellation/shutdown; independent security review. No skipped, xfailed or weakened tests.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, pytest and OpenTelemetry Python for explicit policy semantics, strict contracts, negative security testing and audit provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
