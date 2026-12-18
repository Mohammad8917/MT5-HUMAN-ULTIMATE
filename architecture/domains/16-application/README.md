# 16 — Application

- **Domain ID:** DOM-16-APPLICATION
- **Owner:** Application orchestration
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN
- **Release:** BLOCKED until all applicable CAP gates pass with reproducible evidence.

## Mission and ownership

Coordinate typed use cases and application workflows across approved domain contracts. Validate requests, preserve operation/evidence lineage, sequence dependencies, propagate cancellation/deadlines, expose explicit outcomes, and coordinate lifecycle/recovery/readiness.

Application owns orchestration only. The producing domain owns semantic rules and data meaning; platform owns OS/window/capture adapters; interaction owns UI input; safety owns authorization/deny policy; persistence owns storage/migrations/transactions; presentation owns rendering.

## Non-responsibilities

- No market/chart interpretation, OCR, capture, process/window discovery or drawing geometry.
- No direct MT5 Python API, MQL5 bridge, broker/external market data or hidden tick/depth/history.
- No order execution, account/position management or trading recommendation.
- No direct SQL/filesystem manipulation, vendor adapter ownership, or UI rendering.
- No future Android, Telegram, Email, authentication/recovery or sync implementation in the current phase.

## Dependency policy

Use published typed contracts and ports only. Concrete adapters are wired at the composition root. No private cross-domain imports, direct DB/table access, service locator, hidden singleton or dependency cycle. Every workflow is bounded, cancellable, correlated and fail-closed. Unknown identity/evidence/authorization/postcondition blocks dependent work.

## File ownership index

| File | Unique responsibility |
|---|---|
| `delivery/release_readiness_workflow.md` | Aggregate mandatory release gates and evidence |
| `events/application_event_subscription_lifecycle.md` | Application ownership of event subscription lifecycle |
| `lifecycle/capability_lifecycle_states.md` | Separate availability, runtime lifecycle and acceptance vocabularies |
| `observability/diagnostic_collection_and_correlation.md` | Correlate approved diagnostic artifacts |
| `observability/execution_tracing_and_correlation.md` | Propagate trace/correlation context |
| `observability/metrics_and_performance_telemetry.md` | Aggregate bounded operational metrics |
| `observability/structured_logging_policy.md` | Structured application log event and redaction rules |
| `operations/application_health_and_readiness.md` | Aggregate component health/readiness |
| `operations/crash_reporting_and_diagnostics.md` | Coordinate crash diagnostics and incident classification |
| `operations/degraded_mode_coordination.md` | Declare reduced capability and block dependent workflows |
| `operations/deterministic_shutdown_and_recovery.md` | Coordinate orderly shutdown and recovery checkpoints |
| `operations/diagnostic_and_support_workflow.md` | Controlled support diagnosis and report preparation |
| `operations/diagnostic_bundle_assembly.md` | Assemble bounded, redacted diagnostic bundles |
| `operations/graceful_restart_orchestration.md` | Coordinate safe application restart |
| `operations/operational_status_reporting.md` | Publish non-sensitive operational status |
| `operations/runtime_bootstrap_and_composition_root.md` | Validate startup and wire concrete adapters |
| `operations/runtime_lifecycle_state_machine.md` | Define aggregate runtime lifecycle transitions |
| `orchestration/application_orchestration_boundary.md` | Define application coordination/dependency boundary |
| `requirements/section-09-ci-packaging-and-release/requirement.md` | Decompose CI, package and release requirements |
| `requirements/section-17-product-definition-and-capabilities/requirement.md` | Decompose product mission and CAP-01..CAP-14 |
| `requirements/section-24-capability-lifecycle-and-catalog/requirement.md` | Decompose lifecycle and CAP-01..CAP-32 catalog |
| `requirements/section-27-operations-and-support/requirement.md` | Decompose operational/support obligations |
| `requirements/section-37-future-multiplatform-and-communications/requirement.md` | Record future PC/Android/integration architecture gates only |
| `requirements/section-40-product-roadmap-and-implementation-order/requirement.md` | Decompose roadmap, phase order and checkpoint rules |
| `use_cases/analyze_chart_use_case.md` | Coordinate descriptive chart analysis from fresh visual evidence |
| `use_cases/manage_drawing_proposal_use_case.md` | Coordinate proposal lifecycle without executing drawing |
| `use_cases/observe_terminal_use_case.md` | Coordinate one bounded visual observation cycle |
| `workflows/human_approval_workflow.md` | Bind explicit human approval to one exact permitted action |
| `workflows/level_four_analysis_workflow.md` | Coordinate Level 4 analysis evidence gates |
| `workflows/observation_workflow.md` | Coordinate visual observation state sequence |
| `workflows/recovery_workflow.md` | Reconcile interrupted operations without unsafe replay |

## Normative traceability

- **Constitution:** Sections 9, 17, 24, 27, 37 and 40, plus Sections 25 and 35 where applicable.
- **Capability matrix:** CAP-OBS-001/002, CAP-INTEL-002/003/004, CAP-DRAW-001, CAP-TOOLS-003, CAP-INT-001/002, CAP-DATA-001, CAP-OPS-001, CAP-QUAL-001 and CAP-VAL-001 as relevant to each file.
- **Contracts:** CT-ENG-001, CT-DATA-001, CT-VAL-001, CT-WIN-001..003, CT-INT-001..003, CT-CHART-001/002, CT-INTEL-002/003/004, CT-DRAW-001, CT-TOOLS-001..003, plus the specific event/health/diagnostic contracts in 03-contracts.

Constitution Section 17 CAP-01..CAP-14 and Section 24 CAP-01..CAP-32 are separate catalog labels; do not conflate them with the PH-01 CAP IDs. Requirement files preserve this distinction.

## Future-only boundary

Windows PC packaging, Android, Telegram, Email, account authentication/password recovery and PC–Android communication remain PLANNED — NOT IMPLEMENTED. No package, dependency, service or connection is activated by this architecture reservation. Each future phase requires separate ADR, threat model, tests and explicit owner approval.

## Required domain-wide proof

Typed contract conformance; dependency/no-cycle tests; state-machine and fault injection; real Windows/MT5 evidence for runtime-dependent claims; cancellation/recovery/shutdown; privacy/redaction; capability-specific CAP acceptance; independent validation. No aggregate percentage or file count can substitute for PASS evidence.

## Benchmark rubric

Use relevant practices from Django, FastAPI, Pydantic, SQLAlchemy, pytest, CPython, Ruff, uv and OpenTelemetry Python by domain. This is a review rubric, not a global ranking claim.

**Final boundary:** Specification only. No implementation or capability acceptance is claimed.