# CTR-016 — قرارداد وضعیت سلامت

**File:** `architecture/domains/03-contracts/observability/health_status_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** Application، Platform، Terminal adapters، operations dashboard و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف مشاهده سلامت یک component یا dependency با زمان مشاهده، freshness و دلیل؛ نه تصمیم نهایی برای شروع capability.

## 2. Explicit exclusions

تجمیع پیش‌نیازهای یک capability، اعطای readiness به کل برنامه، restart خودکار یا probe دارای side effect.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: Application، Platform، Terminal adapters، operations dashboard و Validation.
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable IDs، timestamp، diagnostic event و dependency status primitives.

## 5. Forbidden dependencies
health status مبتنی بر process alive تنها، گزارش PASS برای dependency نامعلوم یا health check با side effect.

## 6. Inputs and outputs
ورودی: probe result و component identity. خروجی: HealthStatus versioned با state و reason.

## 7. Contract schema and invariants

CTR-016 is a component/dependency observation. It is an input to, but never a replacement for, CTR-033 RuntimeReadiness.

Required fields:
- `component_id`: stable component/dependency identity.
- `probe_id`: registered probe identity and version.
- `status`: HEALTHY, DEGRADED, UNAVAILABLE or UNKNOWN.
- `observed_at`: timezone-aware UTC observation instant.
- `expires_at` or explicit freshness policy reference: defines when the observation becomes stale.
- `probe_result_ref`: typed result/evidence reference; no free-form success claim.
- `dependency_refs`: optional identities of directly observed dependencies.
- `reason_codes`: registered bounded reason codes; not arbitrary unbounded strings.
- `scope`: exact component/capability/environment to which this observation applies.

HEALTHY means only that this component probe passed at observed_at. It does not imply the whole application is ready, the MT5 target is correctly identified, or an interaction is authorized. Stale/contradictory probe data is UNKNOWN, never HEALTHY.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Probe timeout, missing evidence, stale expiry, contradictory probes or unrecognized status produce UNKNOWN/UNAVAILABLE as appropriate. A probe must be bounded and read-only; a probe result cannot authorize an action.

## 9. Security and privacy
عدم افشای host secrets، paths یا account details؛ endpoint access controlled.
- Redact secrets and personal data before export; enforce access, retention and data minimization.
- Observability metadata is not an authorization credential.

## 10. State ownership and concurrency
probe bounded و cancellable؛ concurrency limit؛ no probe storms.
- Contract records are immutable; aggregation/transport state belongs to adapter implementations.
- Async/task/thread propagation and queue bounds must be explicit.

## 11. Lifecycle and compatibility
- Stable schema IDs and versions; additive changes require compatibility tests.
- Exporter outages must not silently block safety-critical work; loss/backpressure is observable.
- Shutdown flush policy and bounded timeout belong to adapter conformance requirements.

## 12. Requirement and CAP traceability

- Engineering Constitution §§7–10, 25–27, 40 as applicable.
- PH-01 G-IDENTITY, G-PRIVACY, G-LIFECYCLE and G-TRACE as applicable.
- CAP-OPS-001 covers probe resource lifecycle; CAP-QUAL-001 covers contract/CI conformance; CAP-VAL-001 covers independent acceptance.
- CTR-033 consumes component health observations to derive capability-scoped readiness; health status itself is not a readiness verdict.

## 13. Required tests

1. HEALTHY requires a fresh successful probe with exact component/probe identity and evidence.
2. Expired, missing, timed-out or contradictory probe results cannot be HEALTHY.
3. Prove a component HEALTHY does not automatically make RuntimeReadiness READY.
4. Probe is read-only and has no interaction/authorization side effect.
5. Probe deadline/cancellation and concurrency limits are enforced; exact numeric budgets remain OPEN until workload evidence.
6. Verify reason codes are registered and bounded; no secret/PII in status or diagnostics.
7. Test dependency outage, recovery, stale observations and probe exporter failure.

## 14. Acceptance evidence
probe logs، timestamps، dependency evidence و adapter conformance.
Evidence must include schema hash, signal source, environment, tool versions, test layer, expected/actual result, loss metrics and verifier.

## 15. Release gates
- No secret/PII leakage or unbounded cardinality/buffering.
- Unknown/stale status must not become healthy or verified.
- Observability failure must be visible and must not bypass safety controls.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare component-health semantics with OpenTelemetry health/diagnostic conventions and FastAPI health endpoint patterns. This is not a ranking claim; acceptance requires freshness, component scope and separation from readiness.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
