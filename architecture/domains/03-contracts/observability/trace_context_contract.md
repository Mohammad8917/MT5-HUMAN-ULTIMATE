# CTR-020 — قرارداد زمینه trace

**File:** `architecture/domains/03-contracts/observability/trace_context_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains، Application، adapters و telemetry exporters.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف context علّی trace/span برای propagation کنترل‌شده بین task/domain boundaries؛ بدون ایجاد span، telemetry export یا اعطای authorization.

## 2. Explicit exclusions
ایجاد span، ارسال به backend یا افشای trace context از ورودی untrusted بدون validation.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains، Application، adapters و telemetry exporters.
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
stable identifiers، timestamp و diagnostic/event envelopes.

## 5. Forbidden dependencies
trace ID اعتمادشده از ورودی بیرونی، baggage آزاد/حساس، span context بدون validation و context loss پنهان.

## 6. Inputs and outputs
ورودی: validated trace context یا new context request. خروجی: immutable context با trace/span/parent identifiers.

## 7. Schema and invariants

Required fields:
- `trace_id`: opaque trace identity with exact registered format/version.
- `span_id`: identity of the current span.
- `parent_span_id`: optional direct parent span identity.
- `trace_flags`: registered bit/enum semantics; untrusted sampled flags are not authorization.
- `tracestate`: optional bounded vendor state with strict syntax and allowlisted keys.
- `propagation_source`: INTERNAL_TRUSTED or EXTERNAL_UNTRUSTED.
- `created_at`: optional timezone-aware UTC instant for context creation.

Validation requirements:
- IDs must have exact length/encoding/non-zero constraints under the approved propagation standard; malformed values are rejected.
- External context is untrusted until validated and may be restarted/linked rather than blindly adopted.
- Baggage is disabled by default; any future baggage requires an explicit allowlist, classification, size/cardinality bounds and privacy review.
- Trace/correlation IDs are never authentication, authorization, tenant identity or evidence of user consent.
- Context propagation across async/thread/process boundaries must be explicit; no global mutable context.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Malformed IDs/flags, oversized or unregistered tracestate, spoofed external context or invalid parent relationships are rejected or replaced with a fresh internal trace linked by a safe causal reference. No sensitive baggage is propagated.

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

- Engineering Constitution §§7–10, 25–27, 38–41; §38.2 requires correlation IDs across versioned event contracts.
- PH-01 G-PRIVACY, G-PROVENANCE, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers context propagation across task lifecycle; CAP-QUAL-001 covers schema/architecture checks; CAP-VAL-001 covers independent acceptance.
- CTR-020 owns causal context only; CTR-015/018/019 reference it but do not own it.

## 13. Required tests

1. Test valid/invalid ID lengths, encodings, zero values and version-specific parsing under the approved propagation standard.
2. Reject malformed flags and oversized/unregistered tracestate.
3. Verify external context is treated as untrusted and cannot alter authorization.
4. Prove baggage is absent unless an approved allowlist exists; test secret/PII canaries.
5. Test parent-child linkage and context propagation across async/thread boundaries.
6. Verify task cancellation and context cleanup prevent cross-request leakage.
7. Test serialization compatibility and deterministic sanitization.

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

Use OpenTelemetry Context/Trace APIs and semantic conventions as the primary reference. This is not a ranking claim; acceptance requires validated causal propagation, privacy boundaries and no authorization semantics.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
