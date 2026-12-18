# CTR-015 — قرارداد رویداد تشخیصی

**File:** `architecture/domains/03-contracts/observability/diagnostic_event_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observability  
**Consumers:** تمام دامنه‌ها، application، telemetry adapter و validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف رویداد تشخیصی ساختاریافته برای وضعیت، warning، failure و recovery بدون وابستگی به backend telemetry.

## 2. Explicit exclusions
نوشتن log، نمایش UI یا ذخیره telemetry backend.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observability.
- Allowed consumers: تمام دامنه‌ها، application، telemetry adapter و validation..
- Consumers use this public contract only; no direct import of owner internals.

## 4. Allowed dependencies
stable IDs، error taxonomy، trace context و time primitives.

## 5. Forbidden dependencies and behaviors
free-form-only diagnostic، secret/PII، high-cardinality uncontrolled fields یا domain internals.

## 6. Inputs and outputs
ورودی: diagnostic occurrence. خروجی: immutable DiagnosticEvent.

## 7. Contract schema and invariants
event ID، code، severity، component/domain، occurred_at، correlation/trace IDs، safe attributes و evidence refs.
- Types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts carry data/authority only within their declared scope; no implicit privilege.

## 8. Errors and uncertainty
unknown severity/code و malformed attributes reject یا map به explicit unknown؛ never silently drop.
- Invalid, stale, unauthorized or unverifiable data must yield explicit typed outcomes.
- FAIL, BLOCKED, OPEN and NOT PROVEN are distinct and must not be collapsed.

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
- Engineering Constitution §§2, 8, 10, 16, 24–27, 35, 40–41 as applicable.
- Cross-cutting gates: G-SAFE, G-IDENTITY, G-AUTH, G-VERIFY, G-PRIVACY, G-TRACE.
- CAP links: §§10, 25–27, 40؛ CAP-OPS-001/CAP-QUAL-001؛ G-PRIVACY/G-LIFECYCLE.

## 13. Required tests
schema validation، redaction، high-cardinality bounds، duplicate event IDs، dropped-event accounting و serialization.
Include schema/serialization, boundary, negative authorization, idempotency, concurrency and compatibility tests as applicable.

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
مقایسه با OpenTelemetry semantic conventions؛ قبولی: structured, bounded, privacy-safe diagnostics.
Compare typed contract design with Pydantic/FastAPI and observability conventions with OpenTelemetry; this is not a ranking claim. Pass requires deterministic schemas and reproducible independent tests.

## 18. Open decisions
- Exact serialization format, schema registry and compatibility window require approval where not fixed by normative sources.
- Any numeric bounds must be workload-derived, not guessed.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
