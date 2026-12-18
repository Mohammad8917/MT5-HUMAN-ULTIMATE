# 15 — Persistence

- **Domain ID:** DOM-15-PERSISTENCE
- **Owner:** Persistence domain
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN
- **Release disposition:** BLOCKED until all applicable CAP gates pass with reproducible evidence.

## Mission and single ownership boundary

Own durable storage mechanics: repository adapters, schema and migration lifecycle, transaction boundaries, evidence artifact integrity, retention/deletion enforcement, backup/recovery, and canonical persisted timestamp representation.

Persistence owns *how* validated records are stored and recovered. The producing domain retains ownership of *what* those records mean. Persistence MUST NOT infer or repair domain semantics.

## Non-responsibilities

- No chart interpretation, market-structure analysis, OCR, capture, or observation generation.
- No UI automation, MT5 Python API, MQL5 bridge, broker/external market data, or order execution.
- No trading recommendations or authorization decisions.
- No presentation formatting or local-time display conversion.
- No direct imports of other domains' private implementation and no cross-domain table access.

## Dependency and access rules

Consumers use typed, versioned repository/evidence contracts. Domain and application services MUST NOT issue persistence SQL or manipulate storage paths directly. Dependencies point inward to approved contracts; concrete adapters are wired only at the composition root. Cycles are forbidden. Database and filesystem operations use bounded resources, explicit ownership, classified failures and fail-closed integrity behavior.

## File ownership index

| File | Unique responsibility |
|---|---|
| `integrity/evidence_hash_integrity.md` | Digest calculation, verification and integrity failure semantics |
| `integrity/record_immutability_policy.md` | Historical record immutability and supersession |
| `migrations/schema_migration_policy.md` | Versioned schema evolution and recovery-safe migration |
| `operations/crash_artifact_storage_and_integrity.md` | Crash artifact durability and consistency |
| `operations/diagnostic_artifact_atomic_write_and_rotation.md` | Atomic diagnostic artifact publication and rotation |
| `operations/diagnostic_retention_and_purge_policy.md` | Diagnostic retention and purge controls |
| `operations/runtime_checkpoint_and_recovery_records.md` | Durable checkpoints and recovery records |
| `recovery/backup_and_restore_policy.md` | Backup, restore and recovery verification |
| `repositories/analysis_repository_contract.md` | Typed analysis repository port |
| `repositories/evidence_repository_contract.md` | Typed evidence repository port |
| `repositories/observation_repository_contract.md` | Typed observation repository port |
| `requirements/section-25-data-evidence-storage-and-time/requirement.md` | Persistence-owned decomposition of requirement Section 25 |
| `retention/data_retention_and_deletion_policy.md` | Data lifecycle, deletion and retention enforcement |
| `storage/analysis_record_storage_model.md` | Durable analysis record envelope and invariants |
| `storage/evidence_storage_model.md` | Binary evidence artifact and metadata storage |
| `storage/observation_record_storage_model.md` | Observation record envelope and evidence linkage |
| `time/utc_timestamp_storage_policy.md` | Canonical UTC instant storage and timestamp provenance |
| `transactions/transaction_boundary_policy.md` | Transaction ownership, commit/rollback and unknown outcomes |

Each file has one bounded responsibility. This index does not authorize implementation or override its detailed contract.

## Normative traceability

- **Requirement set:** Section 25 — data/evidence storage and time.
- **Primary capability:** CAP-DATA-001 — evidence and domain persistence.
- **Supporting capabilities:** CAP-OPS-001 (resource lifecycle/recovery) and CAP-VAL-001 (independent validation).
- **Primary persistence contract:** CT-DATA-001, plus the semantic contracts owned by the producing domains.
- **Cross-cutting gates:** G-LIFECYCLE, G-PRIVACY and G-TRACE, plus integrity/provenance requirements applicable to each operation.

CAP-DATA-001 requires stable identity, provenance, schema version, timestamps, explicit atomicity/consistency, migration/recovery testing, integrity verification, and approved retention/privacy/access controls. A lower-level test or storage mock does not prove target-runtime acceptance.

## Required domain-wide proof

1. Typed repository contract conformance and schema compatibility.
2. Actual database constraint, transaction, locking and migration tests.
3. Evidence hash verification, missing/corrupt/orphan/dangling-reference detection.
4. Crash and disk-full fault injection, backup/restore and reconciliation.
5. UTC-aware timestamp, DST boundary, precision and clock-skew tests.
6. Retention, deletion, access-control, redaction and privacy evidence.
7. Architecture tests proving no direct SQL/filesystem bypass and no dependency cycles.
8. Independent evidence review tied to exact commit, build, adapter and environment.

## Open decisions

Database/storage backend details, encryption, retention duration, maximum artifact sizes, concurrency/performance budgets, backup RPO/RTO and durability settings require explicit governance decisions and target measurements. No numeric threshold is invented by this domain index.

## Benchmark rubric

Use relevant practices from CPython, Django, SQLAlchemy, Pydantic, pytest and OpenTelemetry Python as domain-specific review references. This is not a global ranking claim and does not imply equivalence or certification.

**Final boundary:** This domain is specification-only. No implementation or capability acceptance is claimed.