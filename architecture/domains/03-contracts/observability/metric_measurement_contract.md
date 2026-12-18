# CTR-017 — قرارداد اندازه‌گیری metric

**File:** `architecture/domains/03-contracts/observability/metric_measurement_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains و metrics exporters.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف metric measurement با name, unit, temporality, aggregation, dimensions و bounds مستقل از backend.

## 2. Explicit exclusions
محاسبه business KPI بدون تعریف owner یا ارسال به backend.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains و metrics exporters..
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable IDs، timestamp، typed numeric primitives و privacy classification.

## 5. Forbidden dependencies
unbounded cardinality، ambiguous unit، metric name collision، raw PII labels و histogram bucketهای حدسی.

## 6. Inputs and outputs
ورودی: measurement event. خروجی: typed MetricMeasurement.

## 7. Schema and invariants
name، instrument type، unit، value, temporality, aggregation, bounded attributes, resource identity و timestamp.
- Units, timestamp semantics, cardinality bounds, field sensitivity and versioning are explicit.
- Unknown or stale values must never be reported as a healthy/valid state by default.

## 8. Errors and uncertainty
invalid unit/type، NaN/Inf، overflow، unknown instrument و excessive attributes reject/flag شوند.
- Preserve UNKNOWN, DEGRADED and UNAVAILABLE as distinct from HEALTHY.
- Invalid measurements/context are rejected or marked with explicit diagnostics.

## 9. Security and privacy
labels نباید secret/PII داشته باشند؛ cardinality و retention محدود.
- Redact secrets and personal data before export; enforce access, retention and data minimization.
- Observability metadata is not an authorization credential.

## 10. State ownership and concurrency
thread-safe aggregation semantics و temporality reset واضح؛ bounded memory.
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
unit consistency، NaN/Inf rejection، cardinality limits، concurrency aggregation، reset/temporality و redaction tests.
Also require schema/serialization, boundary, concurrency, privacy, failure/backpressure and compatibility tests as applicable.

## 14. Acceptance evidence
metric schema, instrument definitions, cardinality report و exporter conformance.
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
مقایسه با OpenTelemetry metrics API؛ قبولی: semantic units, bounded cardinality و aggregation دقیق.
Use OpenTelemetry Python semantic conventions and signal APIs as the primary reference; this is not a ranking claim. Pass requires bounded, privacy-safe, interoperable and reproducible contracts.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
