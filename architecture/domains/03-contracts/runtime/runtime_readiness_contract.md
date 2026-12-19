# CTR-033 — قرارداد آمادگی runtime

**File:** `architecture/domains/03-contracts/runtime/runtime_readiness_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، Platform، Terminal, Interaction و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف verdict آمادگی برای یک capability مشخص، بر اساس تجمیع پیش‌نیازهای ضروری و شواهد تازه؛ مستقل از سلامت منفرد یک component.

## 2. Explicit exclusions

راه‌اندازی terminal، اجرای probe دارای side effect، اعطای authorization یا اعلام readiness کلی بر اساس process alive.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، Platform، Terminal, Interaction و Validation.
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
health status، configuration snapshot، target identity و safety policy status.

## 5. Forbidden dependencies
readiness بدون identity verification، stale prerequisite، readiness = liveness یا bypass کردن human confirmation.

## 6. Inputs and outputs

ورودی: capability ID، required/optional prerequisite registry، component HealthStatus records، verified target identity، config generation و safety policy state. خروجی: capability-scoped RuntimeReadiness با READY/DEGRADED/NOT_READY/UNKNOWN و reason list.

## 7. Contract schema and invariants

CTR-033 is an aggregate gate for one named capability and one target/runtime generation. It consumes CTR-016 component health observations but does not duplicate their meaning.

Required fields:
- `readiness_id`: stable identity for this evaluation.
- `capability_id`: exact capability whose prerequisites are evaluated.
- `target_identity_ref` and `target_generation`: verified target identity and generation where applicable.
- `config_generation` and `policy_version`: exact validated immutable configuration and safety policy versions.
- `prerequisite_results`: complete list of required/optional prerequisite IDs, status, evidence ref and freshness.
- `status`: READY, DEGRADED, NOT_READY or UNKNOWN.
- `observed_at` and `expires_at`: timezone-aware UTC instants/freshness bound.
- `reason_codes`: registered, bounded explanations.

Status invariants:
- READY requires every mandatory prerequisite to be fresh, verified and compatible, including target identity and safety policy where the capability needs them.
- DEGRADED is allowed only when missing dependencies are explicitly optional for this capability and the remaining capability is still safe. It never means that a mandatory prerequisite may be bypassed.
- NOT_READY means at least one mandatory prerequisite is known to be unavailable/failed.
- UNKNOWN means a mandatory prerequisite is stale, ambiguous, contradictory or unverifiable.
- Readiness is capability-scoped; READY for observation does not imply READY for visual interaction or persistence.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Any missing/stale/ambiguous mandatory prerequisite prevents READY. A health status alone cannot prove target identity, human approval or post-action verification. No readiness record grants authorization or triggers startup/interaction.

## 9. Security and privacy
عدم افشای secrets و account data؛ readiness output sanitized.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
snapshot readiness coherent across generations؛ concurrent probe timeout و bounded fan-out.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 24–27, 35, 40 as applicable.
- PH-01 gates: G-IDENTITY, G-AUTH, G-SAFE, G-LIFECYCLE and G-TRACE.
- CAP-OBS-001 supports target identity evidence; CAP-INT-001 supports authorization denial/allowlist; CAP-OPS-001 supports lifecycle and recovery.
- CTR-016 owns component/dependency health observation; CTR-033 owns aggregate readiness for a named capability.

## 13. Required tests

1. Missing, stale, contradictory or unknown mandatory prerequisite cannot produce READY.
2. READY for one capability cannot be reused as readiness for a different capability or target generation.
3. DEGRADED is accepted only when every absent prerequisite is explicitly registered optional for that capability and safety is preserved.
4. A process-alive signal alone cannot produce READY.
5. Verified target identity, current config generation and required safety policy are mandatory for capabilities that depend on them.
6. Human approval is checked at action time; readiness cannot stand in for approval.
7. Inject stale target, config generation mismatch, dependency outage, contradictory probes and probe timeout; expect NOT_READY/UNKNOWN, never READY.
8. Test expiry, cancellation and bounded aggregation; exact numeric timeouts remain OPEN until target workload evidence.

## 14. Acceptance evidence
readiness snapshot، target identity proof، config/policy versions و test evidence.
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

Compare capability-readiness semantics with dependency-aware service readiness patterns. This is not a ranking claim; acceptance requires capability-scoped, fresh, fail-closed prerequisite aggregation.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
