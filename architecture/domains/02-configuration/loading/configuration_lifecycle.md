# CFG-002 — چرخه عمر تنظیمات

**File:** `architecture/domains/02-configuration/loading/configuration_lifecycle.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Lifecycle  
**Consumers:** composition root، application startup/shutdown و domain configuration consumers.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف چرخهٔ load→parse→validate→resolve→publish→retire و تضمین snapshot معتبر برای مصرف‌کنندگان.

## 2. Explicit exclusions
اجرای عملیات runtime، hot-reload دلخواه یا مدیریت lifecycle سرویس‌های دامنه.

## 3. Ownership and consumers
- Exclusive owner: Configuration Lifecycle.
- Allowed consumers: composition root، application startup/shutdown و domain configuration consumers.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
validated configuration snapshot contract و lifecycle orchestration.

## 5. Forbidden dependencies and behaviors
مصرف تنظیمات نیمه‌اعتبارسنجی‌شده، global mutable config، reload وسط عملیات بدون versioning و mutation از مصرف‌کننده.

## 6. Inputs and outputs
ورودی: source documents و profile. خروجی: immutable versioned snapshot یا startup failure.

## 7. Configuration lifecycle state machine

The lifecycle owner is CFG-002. The canonical states are:
- UNINITIALIZED: no configuration source has been captured.
- SOURCES_CAPTURED: only approved source snapshots and source identities have been captured.
- PARSED: all registered documents parsed without executing content.
- VALIDATED: every field conforms to one pinned CFG-010 schema version.
- RESOLVED: source precedence and profile resolution are complete; secret references have only passed the configuration-level reference checks defined by CFG-008. This state does not mean secret material has been retrieved. Secret material is resolved only at the authorized use boundary under CFG-008 and is never part of a candidate or published snapshot.
- PUBLISHED: one complete immutable generation is atomically visible to consumers.
- FAILED: any mandatory stage failed; no new generation is published.
- STOPPING/STOPPED: dependent consumers have stopped or released their configuration leases and resources.

Only the forward sequence above may publish a generation. Any failure or cancellation that is accepted before CFG-007's atomic publication commit point transitions the candidate to FAILED and leaves the previously published generation unchanged. CFG-007 owns the linearization point and the deterministic arbitration of cancellation racing with publication; CFG-002 MUST NOT infer or implement a second publication boundary. Once CFG-007 confirms the commit point has passed, cancellation MUST NOT retroactively unpublish or roll back that generation. Any subsequent application shutdown is a separate lifecycle operation and must follow the normal consumer/resource shutdown contract. There is no PARTIALLY_VALID or DEGRADED publication state for mandatory configuration.

The composition root owns orchestration. CFG-002 owns lifecycle semantics; CFG-007 owns snapshot generation, reader leases and any future reload behavior. Domain consumers receive only a validated immutable snapshot and cannot trigger loading or mutate it.

## 8. Error and uncertainty behavior
مقادیر secret فقط reference؛ خطاهای config نباید value حساس را log کنند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
publish اتمیک؛ مصرف‌کنندگان snapshot ثابت می‌گیرند؛ retired snapshot تا پایان leaseهای مجاز زنده می‌ماند.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

CFG-002 is the sole owner of the startup lifecycle state machine. Concurrent startup requests must join one identified initialization attempt or receive a typed ALREADY_INITIALIZING/CONFLICT result; they must not run competing publishers. The composition root coordinates dependencies, while CFG-002 governs legal state transitions. Published generations are immutable; readers pin one generation and never observe a candidate under construction.

## 11. Lifecycle and resources

Startup acquires only resources declared by the dependency graph and records each successful acquisition for reverse-order cleanup. Failure at any stage triggers bounded rollback of resources already acquired; cleanup failures are preserved as secondary failures and never mask the primary startup failure. Shutdown is idempotent and safe from every partial-startup state. Numeric deadlines remain OPEN until workload evidence and an ADR approve them.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 requires validated single-schema configuration, immutable runtime state, designed reload lifecycle and deterministic shutdown; §4 defines Python compatibility policy.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: startup validation before interaction, cancellation/timeout propagation, deterministic shutdown and resource cleanup.
- CAP-QUAL-001: reproducible CI and enforced architecture/quality gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities and are not direct configuration acceptance CAPs.

## 13. Required lifecycle acceptance tests

1. Verify every permitted state transition; reject every skipped, reversed or repeated invalid transition.
2. Inject failure at source capture, parse, schema validation, precedence resolution and profile resolution; assert state FAILED and zero partial publication. Separately test secret resolution at the authorized use boundary: a denied, unavailable, invalid or expired reference blocks the dependent capability and emits a redacted typed failure; it must not expose secret material or silently fall back. Whether a particular secret is a startup-critical prerequisite that must prevent initial publication remains OPEN pending an owner-approved dependency classification.
3. Prove missing/invalid mandatory configuration blocks application readiness before any MT5 interaction is enabled.
4. Cancel during every blocking stage; assert cancellation propagates, resources close and no orphan task/handle remains.
5. Start with a valid generation, then fail a candidate load; assert the existing generation and all pinned readers remain unchanged.
6. Verify published snapshots are immutable and include schema version, generation, profile identity and source provenance.
7. Verify shutdown from every partial-startup state is deterministic, idempotent and bounded by an approved timeout; the numeric timeout remains OPEN until workload evidence/ADR.
8. Verify no secret value is present in lifecycle events, candidate/published snapshots, logs, traces or failure reports. Secret retrieval occurs outside snapshot construction at the authorized use boundary.
9. Run concurrency/fault tests at actual resource boundaries; mock-only tests do not prove OS/provider lifecycle behavior.
10. Ensure every state transition and test result is traceable to a requirement, contract, exact commit and evidence artifact.

## 14. Objective acceptance evidence

Acceptance requires a reviewed lifecycle state-transition table, resource ownership mapping, passing transition/fault/cancellation/concurrency tests, proof that invalid configuration prevents interaction startup, and commit-bound reports independently reviewed under CAP-VAL-001. Any untested transition, partial publication, orphan resource or missing timeout/shutdown decision keeps Acceptance = NOT PROVEN and Release = BLOCKED.

## 15. Release gates
- Invalid or ambiguous mandatory configuration must never silently become a usable default.
- All profile combinations preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys are versioned; removals/renames require migration/deprecation policy.
- New source types or secret providers require dependency/security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison (non-ranking)

Compare the lifecycle boundary with Django's application configuration/startup discipline, Pydantic's immutable validated settings patterns and the resource-lifecycle expectations in OpenTelemetry Python. This is a domain-specific review rubric, not an equivalence or ranking claim. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions and blockers
- **Cross-domain provenance contract blocker (03-contracts):** The owner branch `03-contracts` now contains CTR-010, but it is explicitly NOT ACCEPTED and its field-level schema is OPEN under CTR-035 §5. Its dependent CTR-009 EvidenceReference is also NOT ACCEPTED and lacks the mandatory field-level schema. The `02-configuration` branch snapshot still has the earlier zero-byte CTR-010 file because the owner-branch changes have not been merged or otherwise incorporated. CFG-002 requires source provenance in the published generation, but no accepted shared contract currently establishes the exact reference schema, digest semantics, capture/version boundaries or lineage requirements. CFG-002 MUST NOT invent a parallel lifecycle-specific provenance schema. Generation provenance and its acceptance remain NOT PROVEN until Contracts completes and approves CTR-009/010 and the approved versions are available to this branch.


- Exact resource acquisition and reader-lease mechanism for each supported runtime.
- Numeric startup/shutdown/cancellation deadlines and resource ceilings; establish from target workload and approve through ADR.
- Whether any production reload is enabled; default remains DISABLED under CFG-007.
- Rollback/last-known-good behavior and compatibility of old/new consumer generations.
- Approved source classes, source precedence, schema field inventory, platform/profile registry and secret provider as defined by CFG-001/003/004/005/006/008/010.
- ADR-PLAT-001 records minimum Python 3.13 and excludes Python 3.12. Constitution §§4 and 19 are harmonized in `01-foundation`; configuration metadata/lock/CI alignment and exact runtime compatibility evidence remain required.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.


## 20. Review status

**Specification:** Lifecycle states and failure semantics clarified; target-specific resource budgets and provider details remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This section supersedes earlier generic lifecycle and acceptance wording in this file.
