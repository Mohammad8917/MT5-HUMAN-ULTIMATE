# CTR-018 — قرارداد رویداد log ساختاریافته

**File:** `architecture/domains/03-contracts/observability/structured_log_event_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains، application، log adapters و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف log record قابل پردازش ماشینی با severity، timestamp، context و redaction metadata.

## 2. Explicit exclusions
نوشتن در فایل/console، انتخاب logging backend یا ثبت متن آزاد نامحدود.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains، application، log adapters و validation..
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
diagnostic event، error taxonomy، trace context و time primitives.

## 5. Forbidden dependencies
secret/PII، unstructured-only critical logs، arbitrary object serialization، unbounded fields و log injection.

## 6. Inputs and outputs
ورودی: log event. خروجی: immutable StructuredLogEvent.

## 7. Schema and invariants
timestamp، level، event code، logger/component، message template ID، bounded attributes، correlation/trace IDs و redaction state.
- Units, timestamp semantics, cardinality bounds, field sensitivity and versioning are explicit.
- Unknown or stale values must never be reported as a healthy/valid state by default.

## 8. Errors and uncertainty
invalid severity، oversized attribute و untrusted newline/control chars sanitize/reject شوند.
- Preserve UNKNOWN, DEGRADED and UNAVAILABLE as distinct from HEALTHY.
- Invalid measurements/context are rejected or marked with explicit diagnostics.

## 9. Security and privacy
default redaction، access scope، retention classification و no credential logging.
- Redact secrets and personal data before export; enforce access, retention and data minimization.
- Observability metadata is not an authorization credential.

## 10. State ownership and concurrency
non-blocking bounded delivery; dropped log count visible; no recursive logging loops.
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
secret scanning in logs، injection, attribute bounds، serialization, dropped record accounting و correlation propagation.
Also require schema/serialization, boundary, concurrency, privacy, failure/backpressure and compatibility tests as applicable.

## 14. Acceptance evidence
sanitized fixtures، schema hash، log pipeline conformance و loss metrics.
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
مقایسه با OpenTelemetry Logs data model؛ قبولی: structured, redacted, bounded و correlated.
Use OpenTelemetry Python semantic conventions and signal APIs as the primary reference; this is not a ranking claim. Pass requires bounded, privacy-safe, interoperable and reproducible contracts.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
