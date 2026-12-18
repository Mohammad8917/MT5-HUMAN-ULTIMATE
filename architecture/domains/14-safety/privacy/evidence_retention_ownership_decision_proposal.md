# Evidence Retention and Deletion Ownership — Cross-Domain Decision Proposal

**Document ID:** SAFE-DECISION-PROPOSAL-RET-001  
**Document type:** Cross-domain architecture decision proposal; not an approved ADR  
**Proposed policy owner:** 14-safety  
**Affected domains:** 02-configuration, 03-contracts, 06-observation, 14-safety, 15-persistence, 16-application, 18-validation  
**Status:** PROPOSED — NOT APPROVED; NOT IMPLEMENTED  
**Acceptance:** NOT PROVEN  
**Release:** BLOCKED until the owning domains approve the decision, the shared contract is versioned, and all applicable gates pass.

## 1. Purpose

Resolve the ownership ambiguity between the safety/privacy policy for evidence retention and the persistence mechanisms that enforce approved retention and deletion decisions. This document proposes a responsibility split for review by the owning domains. It does not itself authorize collection, retention, export, legal holds, deletion, or configuration changes.

## 2. Evidence reviewed

The proposal is grounded in the following repository documents as inspected on the recorded owner branches:

- `14-safety/privacy/evidence_retention_privacy_policy.md` — SAFE-PRIV-001.
- `14-safety/requirements/section-07-security-and-privacy/requirement.md` — SAFE-REQ-007.
- `15-persistence/retention/data_retention_and_deletion_policy.md` — PERSIST-RET-001.
- `15-persistence/operations/diagnostic_retention_and_purge_policy.md` — PERSIST-OPS-003.
- `15-persistence/requirements/section-25-data-evidence-storage-and-time/requirement.md` — PERSIST-REQ-025.
- `03-contracts/README.md` — CTR-035 public contract catalog and ownership boundary.
- PH-01 Capability Acceptance Matrix, specifically CAP-DATA-001 and gates G-PRIVACY, G-PROVENANCE, G-LIFECYCLE and G-TRACE.

The reviewed sources establish purpose limitation, data minimization, privacy controls, persistence integrity, auditable purge, and protection of records under an approved hold. They do not jointly establish a complete, approved record-class schedule or the authority and lifecycle semantics for holds and disposal.

## 3. Confirmed ownership conflict

SAFE-PRIV-001 assigns 14-safety ownership of purpose limitation, access, retention and disposal requirements, but does not define record classes, approved periods, legal-hold authority, review cadence, or per-class disposal outcomes.

PERSIST-RET-001 assigns 15-persistence ownership of record-class retention, deletion eligibility, legal/approved holds and deletion evidence, while also stating that retention/deletion follows 14-safety. This mixes policy decisions with technical enforcement and leaves the decision authority unclear.

PERSIST-OPS-003 specifies purge mechanics and auditability but does not supply an approved diagnostic record taxonomy, retention schedule, purge trigger semantics or hold-release authority.

CAP-DATA-001 requires persistence conformance, integrity, migration and recovery through CT-DATA-001 and domain-owned semantic contracts. It does not independently approve retention periods, legal rules, or the authority to dispose of a particular evidence class.

## 4. Proposed decision — subject to explicit owner approval

### 4.1 14-safety owns policy semantics

14-safety should own and approve:

- permitted purposes and purpose limitation for each evidence/diagnostic class;
- privacy and data-classification constraints that govern whether a record may be retained or processed;
- the policy authority and review process for any retention rationale or period;
- legal/privacy hold categories, authorized decision-makers, scope, precedence and release authority, subject to jurisdiction-specific legal review;
- whether a record class may be deleted, anonymized, aggregated, archived or retained under an explicitly approved exception;
- authorization requirements for export, access and disposal;
- policy versioning, policy review cadence and fail-closed behavior when policy is missing, expired or ambiguous.

14-safety must not implement database deletion, filesystem purge, backup compaction, blob removal or repository transactions.

### 4.2 15-persistence owns enforcement mechanics

15-persistence should own and implement, only after receiving an approved policy contract:

- durable storage of the approved record-class and policy-version references;
- deterministic evaluation of technical deletion eligibility against the approved policy decision supplied by its owner;
- enforcement of active holds and prevention of purge while a valid hold applies;
- transactional deletion/purge mechanics across records, linked evidence, indexes and references;
- referential-integrity protection, backup/replica handling and documented limits of deletion guarantees;
- idempotent bounded purge execution, partial-failure reporting and safe recovery;
- verifiable deletion evidence and audit records without retaining the deleted sensitive payload;
- backend-specific integrity, migration, crash-recovery and concurrency behavior.

15-persistence must not invent record classes, retention periods, legal interpretations, hold authority, exceptions or policy defaults. It must not turn a missing or ambiguous policy response into permission to delete.

### 4.3 02-configuration owns representation only

02-configuration may expose typed, validated configuration inputs only after the policy owner approves the semantic contract and the cross-domain contract owner approves its schema.

Configuration must not become the authority that decides whether retention is lawful or whether a record may be deleted. No retention-related key, duration, default, exemption or reload behavior is approved by this proposal.

### 4.4 16-application owns orchestration only

16-application may coordinate lifecycle workflows, report status and request policy evaluation or persistence operations through public contracts. It must not independently define retention policy, override holds, or directly delete persisted records.

### 4.5 03-contracts owns shared public schema governance

03-contracts owns the public schema/version and compatibility rules for any shared cross-domain contract. Business semantics remain with the domain that owns the policy or persisted entity. No private cross-domain imports or dependency cycles are permitted.

## 5. Required policy-to-enforcement interaction

The intended dependency direction is:

1. The owning domain identifies the evidence/diagnostic record and its purpose.
2. 14-safety supplies an explicit, versioned policy disposition for the requested lifecycle operation.
3. 15-persistence validates that the policy reference is authentic, current, applicable to the record and sufficient for the requested technical operation.
4. 15-persistence enforces the approved disposition and records verifiable outcome evidence.
5. 16-application coordinates and reports the workflow without acquiring policy or deletion authority.
6. 18-validation independently verifies the policy decision, enforcement behavior and evidence.

If policy identity, scope, version, authorization, hold state or record classification is unknown, the operation must fail closed. A storage error, incomplete purge or uncertain outcome must remain explicitly PARTIAL or UNKNOWN; it must never be reported as successful deletion.

This sequence is a proposed interaction model, not an implemented contract.

## 6. Decisions that remain OPEN and require named owners

The following must be resolved by the appropriate policy/legal and technical owners before any production schema or configuration is approved:

1. Canonical record-class taxonomy and the accountable semantic owner for every class.
2. Data classification, permitted purpose and permitted processing for each class.
3. Authority responsible for approving retention rationale and periods, including jurisdiction-specific legal review.
4. Representation of a retention period, its start event, expiry calculation, review date and early-disposal conditions.
5. Hold types, authority, scope, precedence, evidence, expiry/review and release authority.
6. Permitted disposal outcomes: delete, anonymize, aggregate, archive or explicitly approved exception.
7. Treatment of linked screenshots, derived observations, analysis records, indexes, caches, backups, replicas and prior exports.
8. Required deletion-verification strength and what can or cannot be claimed for backups and external copies.
9. Partial failure, bounded retry, idempotency, transaction boundaries and recovery behavior.
10. Audit evidence content, access controls, retention and protection against reconstructing deleted sensitive payloads.
11. Policy/configuration versioning, migration, rollout, rollback and safe behavior during policy unavailability.
12. Required positive, negative, boundary, concurrency, hold, recovery, privacy and backend integration tests.

No numeric retention period, record class, configuration key, default, deletion algorithm, legal-hold rule or legal-compliance claim is approved here.

## 7. Required public contract contents

After owner approval, 03-contracts should govern a versioned public contract that at minimum makes explicit:

- stable record-class and policy identifiers;
- policy version and applicability scope;
- purpose and data-classification reference;
- policy decision and stable reason code;
- hold state and a non-sensitive hold reference where applicable;
- authorization/approval reference and expiry where required;
- lifecycle operation requested and its idempotency identity;
- effective eligibility decision and its provenance;
- outcome state distinguishing complete, partial, denied and unknown;
- audit/evidence reference and schema compatibility metadata.

This is a checklist for future schema design, not an approved field schema. Field names, types, enum values, serialization, canonicalization and compatibility window remain OPEN pending the contract owner's review and ADR.

## 8. Security, privacy and fail-closed invariants

- No secret, credential, account identifier or unnecessary personal data may be copied into policy records, logs or deletion evidence.
- A screenshot or OCR-derived text cannot establish consent, legal authority or a hold-release decision.
- Missing policy, unknown record class, stale policy version, ambiguous scope, failed authorization or unverifiable hold state means DENY/ABSTAIN.
- A hold cannot be bypassed by configuration, application orchestration, retry, migration, recovery or administrative convenience.
- A purge must not silently skip linked evidence or report complete when any required component remains uncertain.
- Deletion audit records must prove the operation and its scope without preserving the sensitive payload that was meant to be disposed.
- Current product safety invariants remain unchanged: `automated_order_execution=false` and `human_confirmation_required=true`. This proposal does not authorize order execution or any future automated-trading phase.

## 9. Required acceptance and evidence

Before this proposal can become an approved ADR or implementation contract, require:

- explicit recorded approval from 14-safety and 15-persistence owners;
- 03-contracts approval of public schema ownership, versioning and compatibility;
- 02-configuration review of any proposed typed configuration representation;
- 16-application review of orchestration boundaries;
- legal/privacy review by an appropriately qualified reviewer where jurisdiction-specific obligations are involved;
- exact traceability from source clauses and record classes to contract fields, enforcement points, tests and evidence;
- positive and negative policy tests, including unknown/missing policy, expired policy, hold precedence, wrong scope and unauthorized disposal;
- real persistence-backend tests for transaction rollback, linked-record integrity, concurrent purge, crash recovery, backup/restore and partial failure;
- independent 18-validation review with reproducible commands, commit/build identifiers, artifact hashes and explicit PASS/FAIL/NOT PROVEN verdicts.

CAP-DATA-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 and G-PRIVACY/G-LIFECYCLE/G-TRACE are applicable only to the extent defined by their normative acceptance criteria. A document or schema existing is not acceptance evidence.

## 10. Domain-specific engineering benchmark rubric

Review this decision against relevant practices, not a global ranking claim:

- **CPython / Django:** explicit ownership boundaries, stable public interfaces and conservative compatibility evolution.
- **Pydantic / FastAPI:** strict typed boundary validation and rejection of ambiguous or malformed policy input.
- **SQLAlchemy:** separation of persistence mechanics, transaction boundaries and domain semantics.
- **pytest:** exhaustive negative, boundary, concurrency and fault-injection tests with no weakened assertions.
- **OpenTelemetry Python:** traceable lifecycle events and safe diagnostic context without sensitive payload leakage.
- **Ruff / uv:** when implementation begins, enforce reproducible tooling and dependency/build policy; these tools do not replace policy approval or data-governance decisions.

The benchmark is a review rubric only. It does not imply equivalence, certification or a top-project ranking.

## 11. Change control and decision record

This document is a proposal, not an ADR and not an instruction to implement. The owning domains must review it and record one of: ACCEPT, ACCEPT WITH EXPLICIT AMENDMENTS, or REJECT. Any accepted amendments must identify the approving owner, date, exact scope and source evidence. Only after explicit approval may the canonical ADR and shared contract be authored and referenced by dependent specifications.

No branch other than the existing `14-safety` owner branch is created or modified by this proposal. No other domain branch, `main`, implementation source, configuration schema or runtime behavior is changed.

## 12. Current disposition

**Proposal:** PROPOSED — NOT APPROVED.  
**Policy ownership split:** NOT ACCEPTED.  
**Shared contract:** NOT DEFINED / NOT APPROVED.  
**Configuration fields:** NONE APPROVED.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.
