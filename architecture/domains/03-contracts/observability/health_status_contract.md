# CTR-016 — قرارداد وضعیت سلامت

**File:** `architecture/domains/03-contracts/observability/health_status_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** Application، Platform، Terminal adapters، operations dashboard و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف وضعیت سلامت component/dependency به‌صورت قابل سنجش، زمان‌دار و دارای readiness/liveness distinction.

## 2. Explicit exclusions
مدیریت orchestration، restart خودکار یا گزارش سلامت بدون probe واقعی.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: Application، Platform، Terminal adapters، operations dashboard و Validation..
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable IDs، timestamp، diagnostic event و dependency status primitives.

## 5. Forbidden dependencies
health status مبتنی بر process alive تنها، گزارش PASS برای dependency نامعلوم یا health check با side effect.

## 6. Inputs and outputs
ورودی: probe result و component identity. خروجی: HealthStatus versioned با state و reason.

## 7. Schema and invariants
component ID، status HEALTHY/DEGRADED/UNAVAILABLE/UNKNOWN، readiness/liveness، observed_at، freshness, dependency refs و reason codes.
- Units, timestamp semantics, cardinality bounds, field sensitivity and versioning are explicit.
- Unknown or stale values must never be reported as a healthy/valid state by default.

## 8. Errors and uncertainty
stale probe، probe timeout، dependency unknown و contradictory checks باید UNKNOWN/DEGRADED باشند نه HEALTHY.
- Preserve UNKNOWN, DEGRADED and UNAVAILABLE as distinct from HEALTHY.
- Invalid measurements/context are rejected or marked with explicit diagnostics.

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
- Cross-cutting gates: G-PRIVACY, G-PROVENANCE, G-LIFECYCLE and G-TRACE.
- Primary CAP links: CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001.

## 13. Required tests
freshness expiry، timeout، dependency outage، false-positive health، probe side effect، concurrent probe limit و serialization tests.
Also require schema/serialization, boundary, concurrency, privacy, failure/backpressure and compatibility tests as applicable.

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
مقایسه با health/readiness semantics در FastAPI/OpenTelemetry؛ قبولی: stale/unknown هرگز healthy نمایش داده نشود.
Use OpenTelemetry Python semantic conventions and signal APIs as the primary reference; this is not a ranking claim. Pass requires bounded, privacy-safe, interoperable and reproducible contracts.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
