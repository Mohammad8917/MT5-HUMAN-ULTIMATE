# 03 — Contracts

**Document ID:** CTR-035  
**Document type:** Public contract catalog and ownership boundary  
**Owner:** Contracts Architecture  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Acceptance:** NOT PROVEN  
**Release:** BLOCKED until all applicable mandatory gates PASS  
**Branch:** `03-contracts`

## 1. Domain responsibility

Own stable, typed, versioned public contracts shared across domains. This domain defines data shapes, semantic invariants, error/result states, compatibility and producer/consumer obligations. It does not own runtime implementations, adapters, persistence engines, UI automation or domain business rules.

A public contract is not implementation evidence. Producers and consumers remain owned by their respective domains and must pass independent contract and adapter-conformance tests.

## 2. Explicit exclusions

- No domain business logic, runtime adapter or concrete transport implementation.
- No direct dependency on MT5 internals, OS APIs, UI frameworks, database drivers, broker SDKs or telemetry backends.
- No order execution, trading recommendation, account-changing action or authorization bypass.
- No guarantee of exactly-once event delivery from an in-process event bus.
- No claim that a schema is accepted merely because its Markdown file exists.
- No new plugin/extension system without a separate approved requirement, threat model and ADR.

## 3. Complete contract inventory

| ID | Contract file | Exclusive responsibility |
|---|---|---|
| CTR-001 | [Analysis proposal](analysis/analysis_proposal_contract.md) | Evidence-bound descriptive analysis proposal; no execution authority |
| CTR-002 | [Chart snapshot](chart/chart_snapshot_contract.md) | Verified chart identity, viewport and geometry snapshot |
| CTR-003 | [Drawing reconciliation](drawing/drawing_reconciliation_contract.md) | Drawing object identity, ownership and lifecycle reconciliation |
| CTR-004 | [Domain error taxonomy](errors/domain_error_taxonomy.md) | Stable typed failure classification and safe cause context |
| CTR-005 | [Domain event envelope](events/domain_event_envelope.md) | Transport-neutral event semantics, identity and causality |
| CTR-006 | [Event envelope schema](events/event_envelope_contract.md) | Canonical serialized event envelope schema and validation |
| CTR-007 | [Event versioning](events/event_versioning_policy.md) | Event schema evolution, compatibility and deprecation |
| CTR-008 | [Subscription lifecycle](events/subscription_lifecycle_contract.md) | Subscribe/unsubscribe, delivery, cancellation and backpressure semantics |
| CTR-009 | [Evidence reference](evidence/evidence_reference_contract.md) | Immutable reference and integrity metadata for an evidence artifact |
| CTR-010 | [Provenance reference](evidence/provenance_reference_contract.md) | Immutable source-to-result transformation lineage |
| CTR-011 | [Stable identifier](identifiers/stable_identifier_contract.md) | Opaque typed identifier format boundary and uniqueness scope |
| CTR-012 | [Authorized visual action](interaction/authorized_action_contract.md) | One allowlisted visual action with scoped human approval and verification |
| CTR-013 | [Command envelope](messages/command_envelope.md) | Generic typed state-change request metadata; no execution authority |
| CTR-014 | [Query envelope](messages/query_envelope.md) | Bounded read-only request metadata and freshness/deadline semantics |
| CTR-015 | [Diagnostic event](observability/diagnostic_event_contract.md) | Backend-neutral diagnostic occurrence |
| CTR-016 | [Health status](observability/health_status_contract.md) | Time-bound component/dependency health observation |
| CTR-017 | [Metric measurement](observability/metric_measurement_contract.md) | Typed numeric measurement, unit and aggregation semantics |
| CTR-018 | [Structured log event](observability/structured_log_event_contract.md) | Safe structured log record semantics |
| CTR-019 | [Telemetry record](observability/telemetry_record_contract.md) | Common envelope/reference for one typed telemetry signal |
| CTR-020 | [Trace context](observability/trace_context_contract.md) | Validated causal trace/span propagation context |
| CTR-021 | [Visual observation](observation/visual_observation_contract.md) | Evidence-bound observation, region and uncertainty |
| CTR-022 | [Repository port](persistence/repository_port_contract.md) | Vendor-neutral persistence operations and consistency semantics |
| CTR-023 | [Acceptance verdict](results/acceptance_verdict_contract.md) | Formal requirement/CAP acceptance decision |
| CTR-024 | [Operation result](results/operation_result_contract.md) | Outcome of one runtime operation, including partial/unknown effects |
| CTR-025 | [Bounded work](runtime/bounded_work_contract.md) | Work-item deadline, cancellation and execution budget |
| CTR-026 | [Requirement evidence traceability](requirements/section-11-requirements-evidence-and-option-evaluation/requirement.md) | Exact mapping of Constitution §11 to options and evidence |
| CTR-027 | [Capability and PR acceptance traceability](requirements/section-12-capability-and-pull-request-acceptance/requirement.md) | Exact mapping of Constitution §12 to PR/acceptance obligations |
| CTR-028 | [Independent architecture traceability](requirements/section-16-independent-mt5-human-architecture/requirement.md) | Exact mapping of Constitution §16 to product boundaries |
| CTR-029 | [Architecture ownership traceability](requirements/section-23-architecture-ownership-matrix/requirement.md) | Exact mapping of Constitution §23 to unique ownership and dependency rules |
| CTR-030 | [System acceptance traceability](requirements/section-29-system-level-acceptance-matrix/requirement.md) | Exact mapping of Constitution §29 to system-level acceptance |
| CTR-031 | [Failure report](runtime/failure_report_contract.md) | Operational record of failure, partial effects and recovery evidence |
| CTR-032 | [Resource lifecycle](runtime/resource_lifecycle_contract.md) | Ownership and acquire/use/release semantics for runtime resources |
| CTR-033 | [Runtime readiness](runtime/runtime_readiness_contract.md) | Aggregate gate for whether dependent runtime work may begin |
| CTR-034 | [Shutdown signal](runtime/shutdown_signal_contract.md) | Idempotent shutdown/cancellation request and acknowledgments |

CTR-035 is this catalog and ownership boundary. It is not a second schema registry.

## 4. Contract ownership and dependency rules

- Contracts Architecture owns the public schema and semantic version of each CTR ID.
- The domain that creates or mutates a business entity owns its business invariants and state transitions.
- Producers construct only the public contract; consumers depend only on its public schema, never on producer internals.
- Adapters translate between public contracts and platform/vendor mechanisms; they do not redefine contract semantics.
- A contract may reference another contract by stable ID/version; it must not copy or fork that contract's field definitions.
- No circular contract dependency. The dependency graph must be acyclic and checked before acceptance.
- CTR-012 is the only contract in this catalog that represents a proposed visual interaction. CTR-013 is generic command metadata and cannot be used to bypass CTR-012 or Safety authorization.

## 5. Mandatory schema completeness

Each public contract document must use the completeness criteria appropriate to its document type; these criteria must not be conflated:

- **Serialized data contracts** (message, record, request, response, event envelope, identifier, evidence/provenance reference, result or lifecycle signal) must include a field-level schema table. The table must define every required schema attribute listed below.
- **Semantic model contracts** that define domain meaning without owning wire serialization must define typed semantic members, invariants, lifecycle and uncertainty behavior, and an explicit mapping to the single canonical serialized contract. They must not duplicate or independently redefine wire fields. In this catalog, CTR-005 owns event meaning and causality; CTR-006 owns the serialized event envelope. The CTR-005/CTR-006 mapping must be reviewed together.
- **Policy contracts** (including CTR-007) must define normative rules, scope/applicability, decision and compatibility classifications, required approvals, migration/deprecation obligations, failure/unknown behavior, lifecycle, and verifiable positive/negative/boundary tests. They must not be forced into a serialized-field schema or substituted with a requirement traceability matrix.
- **Requirement-traceability specifications** (CTR-026 through CTR-030) must provide a complete, machine-reviewable requirement-to-source-version-to-owner-to-acceptance-predicate-to-test/evidence traceability matrix. They must not be treated as serialized data schemas.
- **Catalog/ownership documents** (including CTR-035) must maintain a complete inventory, unique ownership boundary, dependency rules and status; they are not data schemas or requirement-traceability substitutes.

For each serialized data-contract field, the schema table must define:
  - canonical field name and stable field ID;
  - exact primitive/structured type and serialization representation;
  - required/optional status and nullability;
  - units, coordinate/time frame and precision where relevant;
  - bounds, allowed enum members and unknown-value behavior;
  - default or explicit no-default rule;
  - sensitivity classification, redaction and access scope;
  - owner, producer and authorized consumers;
  - immutability and state/lifecycle semantics;
  - schema version, compatibility/deprecation/migration rule;
  - error behavior and positive/negative/boundary tests.

A field listed only in prose is not a complete schema. Blank/TBD/OPEN metadata is a blocker for implementation of that field. Numeric limits must be measured against the target workload and approved; they must not be invented to make a document appear complete.

## 6. Shared semantic rules

### 6.1 Time and deadlines

- Persisted event/evidence timestamps are timezone-aware UTC values.
- Runtime elapsed-time budgets and timeout measurement use a monotonic clock where appropriate; monotonic values are not persisted as cross-process wall-clock timestamps.
- Absolute expiry/deadline instants use timezone-aware UTC. Naive timestamps are rejected.
- Event contracts include an explicit UTC occurrence time. Capture time, occurrence time, processing time and persistence time are distinct when applicable.
- Clock skew, stale timestamps and expiry boundary behavior require tests.

### 6.2 Cancellation and completion

- Cancellation is a request to stop work, not proof that the work had no side effect.
- A completion result must state whether effects are known absent, known partial, verified complete or unknown.
- Timeout, cancellation, failure, partial completion and unknown outcome are distinct.
- Cleanup failure is not hidden by a cancellation acknowledgment.
- No detached/unbounded task or implicit retry is permitted.

### 6.3 Idempotency and event delivery

- Idempotency scope, key lifetime and duplicate handling are explicit per operation.
- An idempotency key does not create a global exactly-once guarantee.
- Internal event delivery does not imply exactly-once; producer/consumer adapters must state actual delivery guarantees, deduplication behavior and loss accounting.
- Out-of-order delivery is either explicitly supported with sequence/version semantics or rejected/marked unresolved.

### 6.4 Serialization and evolution

- The canonical serialization format, encoding, canonicalization, schema registry and compatibility window remain OPEN until an ADR approves them.
- Unknown fields/enums must follow an explicit version policy; no permissive silent interpretation.
- Breaking changes require a new major schema version, migration plan, consumer impact review and deprecation window.
- Additive changes require old/new producer-consumer compatibility tests.
- No schema version may be reused or silently redefined.

### 6.5 Security and authority

- Public contracts carry typed data and scoped references, not private adapter handles or implicit privilege.
- Trace IDs, correlation IDs, evidence IDs and command IDs are not authorization credentials.
- Secrets and personal/account data are excluded or explicitly classified, access-scoped and redacted.
- Only CTR-012 may represent a proposed visual action; Safety remains the authority that validates approval and denies prohibited actions.

## 7. Contract distinctions — no semantic overlap

| Contract pair/group | Boundary that must remain explicit |
|---|---|
| CTR-005 / CTR-006 | CTR-005 defines event meaning/causality; CTR-006 defines its canonical serialized schema/validation, not a second event model |
| CTR-012 / CTR-013 | CTR-012 is one allowlisted visual action with human approval; CTR-013 is generic command metadata and cannot carry UI execution authority |
| CTR-004 / CTR-024 / CTR-031 / CTR-023 | Error classification, operation outcome, operational failure report and acceptance verdict are four different records |
| CTR-016 / CTR-033 | HealthStatus is a component/dependency observation; RuntimeReadiness is an aggregate decision over verified prerequisites |
| CTR-025 / CTR-032 / CTR-034 | BoundedWork governs task execution budget; ResourceLifecycle governs a resource lease; ShutdownSignal requests coordinated stop |
| CTR-015 / CTR-018 / CTR-019 / CTR-020 | Diagnostic event, log record, telemetry signal envelope and trace context are distinct; no duplicate signal payload ownership |
| CTR-009 / CTR-010 | EvidenceReference identifies an artifact; ProvenanceReference records the derivation graph that produced a result |

## 8. Normative traceability and CAP mapping

- Engineering Constitution §8: concurrency, resources, performance and bounded work.
- Engineering Constitution §10: modular architecture, ownership and public contract boundaries.
- Engineering Constitution §16: independent MT5-HUMAN product boundary and UI-only safety constraints.
- Engineering Constitution §§23–29: ownership, CAPs, evidence, storage, time, testing, security and operations as applicable.
- Engineering Constitution §38.2: typed/versioned contracts, event schema version, correlation ID, UTC time, retry/idempotency semantics and no implicit exactly-once guarantee.
- PH-01 gates: G-SAFE, G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-OWNERSHIP, G-AUTH, G-VERIFY, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: resource lifecycle, cancellation, timeout, recovery and diagnostics.
- CAP-QUAL-001: reproducible build/CI, architecture and supply-chain quality gates.
- CAP-VAL-001: independent traceable acceptance.
- Domain-specific CAP links must be listed only where the contract directly supports their acceptance assertions. A broad mention of a CAP is not proof of coverage.

## 9. Required cross-contract tests

1. Schema registry uniqueness and complete field metadata for every CTR ID.
2. Producer/consumer contract conformance for every declared edge.
3. Serialization round-trip and canonicalization once format is approved.
4. Unknown field, unknown enum, old/new schema and breaking-change compatibility.
5. UTC/monotonic time semantics, expiry, clock skew and deadline boundaries.
6. Cancellation at every blocking boundary; timeout and partial-effect classification.
7. Duplicate delivery, idempotency scope, ordering and replay behavior.
8. Forbidden dependency and cycle detection across the complete contract graph.
9. Security tests for secret/PII redaction, spoofed IDs/context, unauthorized references and oversized payloads.
10. Adapter conformance on actual supported targets; mocks prove only consumer logic.
11. Independent review of evidence bound to exact contract version, producer/consumer versions and commit.
12. Any skipped, xfailed, disabled or weakened mandatory test does not count as PASS.

## 10. Acceptance evidence

Each contract acceptance bundle must contain:
- exact CTR ID and schema version/hash;
- owner, producer and consumer inventory;
- exact source commit and compatible producer/consumer commits;
- approved ADRs for unresolved serialization, versioning, time and numeric limits;
- positive, negative, boundary, concurrency, fault and compatibility test results as applicable;
- architecture graph and prohibited-edge report;
- sanitized fixtures and artifact hashes;
- expected versus actual results and independent verifier.

Documentation presence, file count, branch-ahead status or a green unrelated CI run is not acceptance evidence.

## 11. Open decisions and blockers

- Canonical serialization format, encoding, canonicalization and schema registry.
- Identifier format, uniqueness scope and collision policy.
- Exact error-code namespace and shared error-envelope compatibility.
- Deadline representation, cancellation race semantics and retry policy.
- Event delivery guarantee and ordering scope per adapter.
- Numeric payload, queue, cardinality, buffer, retention and timeout limits.
- Platform-specific evidence storage locator and integrity/hash algorithm.
- Version support window and deprecation duration.
- Any field-level schema metadata still missing in CTR-001..034.

## 12. Review status

**Specification:** Catalog and shared semantic boundaries corrected; field-level schemas and listed ADRs remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Change scope:** Existing `03-contracts` branch only; no new branch, no main change, no merge.
