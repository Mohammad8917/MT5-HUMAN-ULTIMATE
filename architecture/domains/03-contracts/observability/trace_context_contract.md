# CTR-020 — قرارداد زمینه trace

**File:** `architecture/domains/03-contracts/observability/trace_context_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains، Application، adapters و telemetry exporters.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف trace/span context برای اتصال علّی رخدادهای چنددامنه‌ای با propagation rules و trust boundary.

## 2. Explicit exclusions
ایجاد span، ارسال به backend یا افشای trace context از ورودی untrusted بدون validation.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains، Application، adapters و telemetry exporters..
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable identifiers، timestamp و diagnostic/event envelopes.

## 5. Forbidden dependencies
trace ID اعتمادشده از ورودی بیرونی، baggage آزاد/حساس، span context بدون validation و context loss پنهان.

## 6. Inputs and outputs
ورودی: validated trace context یا new context request. خروجی: immutable context با trace/span/parent identifiers.

## 7. Schema and invariants
trace_id، span_id، parent_span_id، trace_flags، tracestate محدود و propagation source.
- Units, timestamp semantics, cardinality bounds, field sensitivity and versioning are explicit.
- Unknown or stale values must never be reported as a healthy/valid state by default.

## 8. Errors and uncertainty
malformed IDs، invalid flags، oversized tracestate و spoofed context باید reject/sanitize شوند.
- Preserve UNKNOWN, DEGRADED and UNAVAILABLE as distinct from HEALTHY.
- Invalid measurements/context are rejected or marked with explicit diagnostics.

## 9. Security and privacy
baggage ممنوع مگر allowlisted و data-classified؛ IDs به‌تنهایی authorization نیستند.
- Redact secrets and personal data before export; enforce access, retention and data minimization.
- Observability metadata is not an authorization credential.

## 10. State ownership and concurrency
context immutable و task-local؛ propagation در async/thread boundaries صریح؛ no global mutable context.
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
context propagation across async/thread, malformed context, spoofing, baggage limits, cancellation and parent-child consistency tests.
Also require schema/serialization, boundary, concurrency, privacy, failure/backpressure and compatibility tests as applicable.

## 14. Acceptance evidence
trace fixtures، propagation test results و exporter conformance.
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
مقایسه با OpenTelemetry Context/Trace API؛ قبولی: context propagation دقیق، محدود و غیرقابل استفاده به‌عنوان مجوز.
Use OpenTelemetry Python semantic conventions and signal APIs as the primary reference; this is not a ranking claim. Pass requires bounded, privacy-safe, interoperable and reproducible contracts.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
