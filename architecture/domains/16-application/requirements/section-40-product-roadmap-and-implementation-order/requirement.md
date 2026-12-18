# Requirement Decomposition — Section 40: Product Roadmap and Implementation Order

- **Requirement ID:** APP-REQ-040
- **Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, Section 40
- **Owner:** Application for workflow/phase orchestration; each domain owns implementation of its capabilities
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Requirement intent
Maintain a complete, dependency-aware and evidence-driven implementation roadmap from baseline stabilization through independent release evaluation. No capability may be implemented ahead of its approved requirements, contract, architecture, threat/failure analysis and test design.

## Mandatory phase ordering
The Constitution Section 40.3 defines PH-00 through PH-18:
- PH-00 independent baseline and inventory.
- PH-01 requirements, CAPs, constraints, acceptance, threat model and delivery plan.
- PH-02 reproducible tooling, Python policy, Ruff/type/test/build/CI.
- PH-03 architecture, contracts, ports, error/event models, composition root and architecture tests.
- PH-04 configuration, safety and lifecycle.
- PH-05 persistence/evidence/migration/transaction/time/recovery.
- PH-06 desktop process/window identity.
- PH-07 capture and bounded monitoring.
- PH-08 image processing/OCR.
- PH-09 chart identity, viewport and coordinates.
- PH-10 Level 4 descriptive analysis.
- PH-11 tool/indicator catalog and selection.
- PH-12 drawing geometry/object lifecycle.
- PH-13 indicator lifecycle.
- PH-14 authorized visual interaction.
- PH-15 end-to-end operation and monitoring.
- PH-16 quality improvements after mandatory Level 4 acceptance gates.
- PH-17 hardening and PC release gates.
- PH-18 independent post-completion evaluation.

This application-domain requirement records coordination and traceability; it does not redefine phase ownership or permit bypassing dependencies.

## Required order within every capability
Requirement → evidence/constraints → acceptance criteria → dependency decision → architecture boundary → threat/failure analysis → test design → implementation → verification → independent review/evidence → checkpoint decision. Direct coding before contract/acceptance design is prohibited by the normative source.

## Module delivery contract
Every module design must declare unique responsibility/non-responsibilities, consumers, allowed/forbidden dependencies, typed API, data model/invariants, state ownership, errors, lifecycle/concurrency/cancellation, security/privacy, tests, acceptance criteria, runtime/optional/dev dependencies and migration/compatibility where relevant. Files/classes/packages are created only for real responsibilities and consumers.

## Traceability manifest
Every requirement/CAP must link to source, priority/phase, prerequisites, owner destination, contract/port, dependencies, test IDs, evidence, work status, acceptance verdict, commit/PR and residual risk. Traceability is bidirectional. File existence, mocks or green CI on an unrelated environment do not prove runtime capability.

## Checkpoint and stop rules
A checkpoint requires mandatory tests, regression checks, Ruff/type/build/dependency lock, architecture boundaries, safety/security/privacy, synchronized contracts/config/schema/docs, target evidence where required, and scope-limited diff. Stop dependent work on safety defect, prohibited order path, unknown target identity, stale evidence, authorization bypass, data corruption, dependency compromise or mandatory test failure. No red item is carried forward by assumption.

## Parallel work and change control
Parallelize only where contracts are stable and ownership does not overlap. Shared schema/API/migration changes require controlled ownership and ordering. Reordering phases requires recorded dependency evidence, risk impact, affected CAPs and explicit owner approval. Newly discovered prerequisites are added to the roadmap before dependent implementation.

## P2 and FUTURE
P2 remains tracked with DEFERRED status and entry criteria; it is not deleted. FUTURE items do not create implementation dependencies or packages before separate approval. Automated trading remains outside current scope and cannot be activated by configuration or dependency changes.

## Completion definition
The main phase is complete only when all in-scope mandatory CAPs PASS with reproducible evidence, no unresolved P0/P1 or critical safety/security issue remains, promised tool coverage is verified on target build, end-to-end MT5/Windows behavior is demonstrated, lifecycle/recovery/backup/performance are tested, dependencies/build/install/rollback are audited, operational documentation is complete, and independent evaluation plus owner decision are recorded.

## Application responsibility
Expose phase/checkpoint status and coordinate readiness evidence. Application must not self-certify domain acceptance or release; independent validation and owner decision remain separate.

## Traceability
- **Normative:** Constitution Section 40.1–40.11; Sections 9, 12, 17, 24 and 28.
- **CAPs:** CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001 and every capability-specific CAP under its domain owner.
- **Contracts:** CT-VAL-001, CT-ENG-001 and capability/phase status contracts.
- **Related files:** delivery/release_readiness_workflow.md, orchestration/application_orchestration_boundary.md, lifecycle/capability_lifecycle_states.md and operations/operational_status_reporting.md.

**Disposition:** Requirement specification only; implementation and acceptance NOT PROVEN.