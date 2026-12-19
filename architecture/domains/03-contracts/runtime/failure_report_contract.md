# CTR-031 — قرارداد گزارش شکست runtime

**File:** `architecture/domains/03-contracts/runtime/failure_report_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، تمام resource-owning domains، Observability و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف گزارش append-only و قابل ردیابی از رخداد شکست، اثرات جزئی، resource state و recovery؛ بدون جایگزینی error taxonomy یا operation result.

## 2. Explicit exclusions
تولید log backend یا retry orchestration.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، تمام resource-owning domains، Observability و Validation.
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
domain error taxonomy، operation result، trace context و evidence reference.

## 5. Forbidden dependencies
گزارش failure با message آزاد، secrets/PII، علت حدسی یا ادعای recovery بدون verification.

## 6. Inputs and outputs
ورودی: failure event و operation context. خروجی: immutable FailureReport.

## 7. Contract schema and invariants

CTR-031 is an operational incident/failure record. It references, but does not duplicate, CTR-004 DomainError and CTR-024 OperationResult.

Required fields:
- `failure_id`: stable report identity.
- `operation_id` and `component_id`: affected operation and owner component.
- `error_ref`: CTR-004 classification reference.
- `operation_result_ref`: CTR-024 final/partial/unknown outcome when available.
- `phase`: registered lifecycle phase where failure occurred.
- `occurred_at`: timezone-aware UTC instant.
- `resource_refs`: CTR-032 resources affected, if any.
- `partial_effect_refs`: explicit evidence of known side effects; never inferred from an exception alone.
- `recovery_state`: NOT_ATTEMPTED, IN_PROGRESS, VERIFIED_RECOVERED, FAILED or UNKNOWN.
- `recovery_evidence_refs`: required for VERIFIED_RECOVERED.
- `correlation_id` and `provenance_ref`: causal/evidence linkage.

Failure reports are append-only per incident. A new recovery attempt adds a linked record/version; it does not overwrite the original failure. VERIFIED_RECOVERED requires independent observation of the recovery postcondition. A retry or restart attempt alone is not proof of recovery.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Unknown cause remains UNKNOWN. Missing postcondition, incomplete cleanup, lost acknowledgement or unverified recovery cannot be converted to VERIFIED_RECOVERED. Do not serialize raw exception repr, secrets, credentials or sensitive paths.

## 9. Security and privacy
redaction، data minimization و audit scope.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
append-only reports؛ concurrent failure aggregation deterministic؛ cancellation distinct.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 24–27, 35, 38–41.
- PH-01 G-IDENTITY, G-LIFECYCLE, G-PRIVACY, G-PROVENANCE and G-TRACE.
- CAP-OPS-001 covers fault handling, recovery, cancellation and cleanup; CAP-VAL-001 applies when the failure report is used as acceptance evidence.
- CTR-004 owns error classification; CTR-024 owns operation outcome; CTR-031 owns incident/failure chronology and recovery evidence.

## 13. Required tests

1. Require error_ref and operation identity; link to CTR-004 and CTR-024 where their records exist.
2. Test known cause versus unknown cause; no guessed cause may be emitted.
3. Test NONE/PARTIAL/UNKNOWN side-effect states and preserve them in the report.
4. Verify recovery_state VERIFIED_RECOVERED requires current postcondition evidence.
5. Inject recovery attempt without verified postcondition; status must remain IN_PROGRESS/UNKNOWN.
6. Verify append-only history across repeated failures/recovery attempts.
7. Redact secret/PII/private-path canaries from all public fields and artifacts.
8. Test UTC timestamp, correlation linkage, schema compatibility and fault-injection behavior.

## 14. Acceptance evidence
failure report artifact، trace IDs، exact commit/environment و post-recovery evidence.
Evidence must bind to contract version/hash, exact commit/build/environment, target identity where relevant, test layer, expected/actual results, artifacts and verifier.

## 15. Release gates
- No unbounded task/resource lifetime or silent cleanup failure.
- UNKNOWN or stale prerequisites cannot become READY/SUCCESS.
- All mandatory consumers pass compatibility and fault tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison

Compare failure chronology with structured incident reporting and OpenTelemetry error events. This is not a ranking claim; acceptance requires append-only history, explicit effect state and independently verified recovery.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
