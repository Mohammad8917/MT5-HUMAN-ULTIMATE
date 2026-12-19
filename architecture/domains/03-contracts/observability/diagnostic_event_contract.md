# CTR-015 — قرارداد رویداد تشخیصی

**File:** `architecture/domains/03-contracts/observability/diagnostic_event_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام دامنه‌ها، application، telemetry adapter و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف معنای یک رخداد تشخیصی immutable برای وضعیت، warning، failure یا recovery؛ مستقل از log/telemetry backend و UI.

## 2. Explicit exclusions
نوشتن log، نمایش UI یا ذخیره telemetry backend.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام دامنه‌ها، application، telemetry adapter و validation.
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable IDs، error taxonomy، trace context و time primitives.

## 5. Forbidden dependencies and behaviors
free-form-only diagnostic، secret/PII، high-cardinality uncontrolled fields یا domain internals.

## 6. Inputs and outputs
ورودی: diagnostic occurrence. خروجی: immutable DiagnosticEvent.

## 7. Schema and invariants

CTR-015 defines the semantic diagnostic occurrence. CTR-018 defines a log representation of a diagnostic; CTR-019 wraps typed telemetry references.

Required fields:
- `diagnostic_id`: stable event identity.
- `diagnostic_code`: registered code; consumers must not parse free-form message text.
- `severity`: INFO, WARNING, ERROR or CRITICAL.
- `component_id` and `domain_id`: registered source identity.
- `occurred_at`: timezone-aware UTC instant.
- `correlation_id` and optional `trace_context_ref`: causal context only.
- `message_template_id`: stable template identity; rendered message is not a machine protocol.
- `attributes`: bounded, typed and classified attributes; no arbitrary object dump.
- `evidence_refs`: optional CTR-009 references.
- `privacy_class` and `redaction_state`: required handling metadata.

A diagnostic event describes an occurrence; it does not assert that a component is healthy, a capability is ready or an operation succeeded. Diagnostic codes and severities are registered and versioned. Numeric attribute count/size limits remain OPEN pending workload/privacy review.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown diagnostic code/severity, invalid timestamp, unsafe attribute or unredacted sensitive value is rejected or mapped to an explicit sanitized unknown diagnostic; it must not be silently dropped.

## 9. Security and privacy
redaction، classification، bounded attribute count/size، log injection resistance.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, attributes and execution scope.

## 10. State ownership and concurrency
immutable event; async transport backpressure/drop semantics defined by adapter; no blocking critical path.
- Contract values are immutable; mutable state belongs to the domain owner.
- Idempotency, ordering, cancellation and deadline semantics must be explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact analysis, migration and deprecation window.
- Replay and retry behavior must be explicitly specified; no unbounded retry.

## 12. Requirement and CAP traceability

- Engineering Constitution §§7–10, 25–27, 38–41.
- PH-01 G-PRIVACY, G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 covers diagnostic resource/lifecycle behavior; CAP-QUAL-001 covers schema/privacy CI checks; CAP-VAL-001 covers independent acceptance.
- CTR-015 owns diagnostic semantics; CTR-018 owns log record representation; CTR-019 owns signal reference envelope.

## 13. Required tests

1. Validate diagnostic code and severity against registries; reject unknown mandatory values.
2. Verify occurred_at is timezone-aware UTC.
3. Reject oversized/unregistered attributes and arbitrary object serialization.
4. Inject secret/PII/path/log-injection canaries; prove redaction before public export.
5. Verify diagnostic event does not imply health/readiness/success.
6. Verify correlation/trace references are syntactically valid but not treated as authorization.
7. Test duplicate diagnostic IDs, deterministic serialization and schema compatibility.
8. Test bounded output and explicit dropped-event accounting at adapter boundary.

## 14. Acceptance evidence
sanitized event fixtures، schema hash، adapter conformance و loss metrics.
Evidence must bind to exact contract version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual results and verifier.

## 15. Release gates
- No forbidden action or implicit authority can be expressed or accepted.
- Contracts remain adapter-agnostic and independent of private implementations.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare semantic diagnostics with OpenTelemetry event/exception conventions. This is not a ranking claim; acceptance requires stable codes, redaction and bounded attributes.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
