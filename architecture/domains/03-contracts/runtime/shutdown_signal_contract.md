# CTR-034 — قرارداد سیگنال خاموش‌سازی

**File:** `architecture/domains/03-contracts/runtime/shutdown_signal_contract.md`  
**Type:** Public cross-domain runtime contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Runtime  
**Consumers:** Application، Platform، adapters، event subscriptions و تمام resource owners.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility

تعریف درخواست هماهنگ و idempotent توقف یک runtime scope با reason، deadline، monotonic phase و component acknowledgments.

## 2. Explicit exclusions

لغو یک work item منفرد، force-kill OS process، آزادسازی مستقیم resource یا تضمین cleanup بدون acknowledgment.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Runtime.
- Allowed consumers: Application، Platform، adapters، event subscriptions و تمام resource owners.
- Runtime implementations remain in their owning domains/adapters; this file defines only the public contract.

## 4. Allowed dependencies
stable IDs، cancellation/deadline primitives و resource lifecycle contract.

## 5. Forbidden dependencies
silent cancellation، unbounded shutdown، swallowing cleanup errors یا accepting new work after shutdown begins.

## 6. Inputs and outputs
ورودی: shutdown request/reason/deadline. خروجی: immutable signal و component acknowledgments.

## 7. Contract schema and invariants

CTR-034 is a coordinated shutdown broadcast. It is not the per-work cancellation scope in CTR-025 and does not itself close resources owned under CTR-032.

Required members:
- `shutdown_id`: stable shutdown request identity.
- `scope_id`: exact runtime/application/component scope.
- `reason`: registered shutdown reason code.
- `initiated_at`: timezone-aware UTC instant.
- `deadline_utc`: optional absolute UTC deadline; elapsed waits use monotonic clock.
- `phase`: REQUESTED, QUIESCING, DRAINING, STOPPING, COMPLETE, TIMED_OUT or UNKNOWN.
- `component_acknowledgements`: per-component state, timestamp and cleanup/evidence reference.
- `correlation_id`: causal diagnostic linkage.

Phase is monotonic. Once REQUESTED is accepted, new work is rejected. Components stop intake, drain or cancel bounded work according to the approved policy, release owned resources, and report acknowledgements. COMPLETE requires every mandatory component to acknowledge completion and all required resource cleanup to be verified. Missing acknowledgements at deadline produce TIMED_OUT/UNKNOWN, never COMPLETE.


**Field-level schema completeness finding — OPEN / BLOCKING**

Section 7 currently describes contract members in prose; it does not provide the mandatory field-level schema table required by CTR-035 §5 for this serialized data contract. The document therefore does not yet establish, for every field, its canonical field name and stable field ID, exact type and wire representation, requiredness/nullability, applicable units/time-frame/precision, approved bounds and unknown-value behavior, default/no-default rule, sensitivity/redaction/access scope, ownership and authorized producers/consumers, lifecycle/immutability, version compatibility/migration, and positive/negative/boundary test obligations.

Do not infer or invent missing field IDs, wire types, bounds, defaults, privacy classifications, ownership, compatibility rules or tests. Each missing attribute remains OPEN pending authoritative evidence and Contracts-owner approval. This contract is NOT READY for implementation or acceptance.

## 8. Errors and uncertainty

Repeated identical shutdown requests are idempotent. Conflicting scope/deadline requests are rejected or merged only under a documented policy. Timeout, cancellation, component failure and cleanup failure remain distinct; no force-kill or cleanup success is implied.

## 9. Security and privacy
signal metadata نباید secret/PII داشته باشد؛ logs redacted.
- Apply least privilege, redaction, bounded diagnostics and access control.
- No secret values in runtime contracts or evidence artifacts.

## 10. State ownership and concurrency
idempotent broadcast، monotonic phase transitions، bounded waits، cancellation propagation و deterministic ordering.
- Contract values are immutable; mutable runtime state belongs to the resource owner.
- Cancellation, idempotency, ordering and concurrency guarantees are explicit.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Resource acquisition/release and shutdown must be bounded, deterministic and observable.
- Breaking changes require consumer impact review, migration and deprecation window.

## 12. Requirement and CAP traceability

- Engineering Constitution §§8, 10, 16, 24–27, 35, 40; §27 explicitly requires stopping capture loops, subscriptions, workers, connections and temporary files.
- PH-01 G-LIFECYCLE and G-TRACE.
- CAP-OPS-001 directly covers shutdown, cancellation, bounded waits and resource cleanup.
- CTR-025 owns per-work cancellation; CTR-032 owns resource close state; CTR-034 owns coordinated stop request/acknowledgment.

## 13. Required tests

1. Test monotonic phase progression and reject backward/illegal transitions.
2. Verify new work is rejected immediately after shutdown request acceptance.
3. Verify repeated identical requests are idempotent and conflicting requests follow an explicit policy.
4. Inject blocked workers, slow consumers, active subscriptions and open resources; require per-component acknowledgements.
5. At deadline, missing acknowledgements produce TIMED_OUT/UNKNOWN, never COMPLETE.
6. Prove COMPLETE requires all mandatory resources closed and all required cleanup verified.
7. Test cancellation propagation and bounded drain; numeric deadline remains OPEN until target workload approval.
8. Test crash/restart recovery without reusing stale approval, target identity or resource handles.

## 14. Acceptance evidence
shutdown trace, acknowledgments, resource leak report, exact build/environment.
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

Compare graceful shutdown with structured concurrency and resource-lifecycle patterns. This is not a ranking claim; acceptance requires bounded, acknowledged, idempotent and fault-tested shutdown.

## 18. Open decisions
- Exact timeout/resource budgets require target workload measurements and approval; do not guess.
- Concrete runtime backend selection is outside this contract.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
