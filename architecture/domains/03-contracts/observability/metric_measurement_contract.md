# CTR-017 — قرارداد اندازه‌گیری metric

**File:** `architecture/domains/03-contracts/observability/metric_measurement_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains و metrics exporters.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف یک measurement عددی typed با instrument، unit، temporality، aggregation و bounded dimensions؛ مستقل از exporter/backend.

## 2. Explicit exclusions
محاسبه business KPI بدون تعریف owner یا ارسال به backend.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains و metrics exporters.
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable IDs، timestamp، typed numeric primitives و privacy classification.

## 5. Forbidden dependencies
unbounded cardinality، ambiguous unit، metric name collision، raw PII labels و histogram bucketهای حدسی.

## 6. Inputs and outputs
ورودی: measurement event. خروجی: typed MetricMeasurement.

## 7. Schema and invariants

Required fields:
- `measurement_id`: stable measurement identity when individual sample identity is required by the instrument.
- `metric_name`: registered stable metric name.
- `instrument_type`: COUNTER, UP_DOWN_COUNTER, GAUGE or HISTOGRAM; other types require registry approval.
- `unit`: explicit registered unit; unitless must be declared, never assumed.
- `value`: finite numeric value or typed histogram buckets/counts; NaN/Inf are invalid.
- `temporality`: CUMULATIVE or DELTA.
- `aggregation`: explicit aggregation function and reset semantics.
- `dimensions`: bounded, registered, low-cardinality attributes; no PII, secrets or unbounded IDs.
- `resource_id`: stable producer/component identity.
- `observed_at`: timezone-aware UTC instant.
- `schema_version`: measurement schema version.

Counter reset, monotonicity, histogram bucket boundaries and dimension cardinality are part of the metric definition, not exporter guesses. No business KPI is defined without a named domain owner and semantic formula. Numeric/cardinality limits remain OPEN pending target workload and privacy approval.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown metric name/type/unit, NaN/Inf, overflow, ambiguous temporality or unregistered high-cardinality dimension is rejected or explicitly reported as invalid; no silent unit conversion or default aggregation.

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
- PH-01 G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers bounded exporter/aggregation lifecycle; CAP-QUAL-001 covers schema/quality enforcement; CAP-VAL-001 covers independent acceptance.
- CTR-017 owns measurement semantics; CTR-019 only wraps a reference to this typed signal.

## 13. Required tests

1. Reject non-finite values, overflow and unit mismatch.
2. Verify every metric name/instrument/unit/temporality/aggregation is registered.
3. Test cumulative/delta reset and monotonic counter semantics.
4. Test histogram boundaries, count/sum consistency and aggregation determinism.
5. Reject unregistered/high-cardinality dimensions and PII/secret labels.
6. Test concurrency aggregation and bounded memory at approved limits.
7. Verify exporter outage/backpressure/loss is visible and cannot block safety-critical domain logic.
8. Test UTC timestamps, serialization, version compatibility and migration.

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

Use OpenTelemetry Metrics API and semantic conventions as the primary reference. This is not a ranking claim; acceptance requires explicit units, temporality, aggregation and bounded dimensions.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
