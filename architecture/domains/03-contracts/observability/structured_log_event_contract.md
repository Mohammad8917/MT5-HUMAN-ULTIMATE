# CTR-018 — قرارداد رویداد log ساختاریافته

**File:** `architecture/domains/03-contracts/observability/structured_log_event_contract.md`  
**Type:** Public cross-domain observability contract  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام domains، application، log adapters و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف representation ساختاریافته و قابل پردازش برای یک log record؛ مستقل از logger/file/console backend و متمایز از معنای DiagnosticEvent.

## 2. Explicit exclusions
نوشتن در فایل/console، انتخاب logging backend یا ثبت متن آزاد نامحدود.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام domains، application، log adapters و validation.
- This schema is backend-neutral; concrete exporters remain outside the contract domain.

## 4. Allowed dependencies
diagnostic event، error taxonomy، trace context و time primitives.

## 5. Forbidden dependencies
secret/PII، unstructured-only critical logs، arbitrary object serialization، unbounded fields و log injection.

## 6. Inputs and outputs
ورودی: log event. خروجی: immutable StructuredLogEvent.

## 7. Schema and invariants

CTR-018 defines the log record representation. When a record describes a registered diagnostic occurrence, it references CTR-015; it does not redefine diagnostic codes or operation outcomes.

Required fields:
- `log_record_id`: stable record identity.
- `timestamp`: timezone-aware UTC emission/record time; event occurrence time is separately referenced when different.
- `level`: INFO, WARNING, ERROR or CRITICAL; mapping from diagnostic severity is explicit.
- `event_code` or `message_template_id`: registered code/template; arbitrary message text is not a machine protocol.
- `component_id`, `domain_id` and optional `operation_id`.
- `correlation_id`, `trace_context_ref` and optional `diagnostic_ref`.
- `attributes`: bounded typed allowlisted attributes.
- `redaction_state` and `privacy_class`: required before export.
- `exception_ref`: optional sanitized CTR-004 reference; raw traceback/repr is not public by default.

No arbitrary object serialization, secret/PII logging or unbounded attributes. Log transport/drop/backpressure behavior belongs to adapter conformance and must be observable.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Invalid level/code, malformed timestamp, untrusted control characters, secret canary or oversized attributes are rejected/sanitized. A log record does not prove a diagnostic was resolved, an operation succeeded or a capability is ready.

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
- PH-01 G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers bounded delivery/shutdown; CAP-QUAL-001 covers redaction/schema checks; CAP-VAL-001 covers independent acceptance.
- CTR-015 owns diagnostic occurrence semantics; CTR-018 owns log record representation; CTR-019 owns signal-reference envelope.

## 13. Required tests

1. Verify level and message template/code are registered.
2. Reject/sanitize CR/LF/control-character injection and oversized values.
3. Inject secret/PII/account/path canaries and prove they are absent from serialized records and artifacts.
4. Verify correlation/trace/diagnostic references preserve identity without exposing credentials.
5. Verify exception serialization uses safe references and never raw repr/traceback by default.
6. Saturate bounded log queue; prove loss/drop count is visible and no unbounded memory or blocking critical path.
7. Test schema serialization, UTC timestamp and compatibility.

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

Use OpenTelemetry Logs data model as the primary reference. This is not a ranking claim; acceptance requires structured, redacted, bounded and correlated records.

## 18. Open decisions
- Numeric cardinality, buffer, retention and sampling limits require workload and privacy review; do not guess.
- Exporter/backend selection is outside this contract and requires separate architecture approval.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
