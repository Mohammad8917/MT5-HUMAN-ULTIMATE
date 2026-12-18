# Analysis Record Storage Model

- **Specification ID:** PERSIST-STOR-001
- **File:** `architecture/domains/15-persistence/storage/analysis_record_storage_model.md`
- **Domain owner:** 15-persistence
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## 1. Single responsibility
Define the persistence representation and storage invariants for a completed, domain-produced analysis record. This file owns durable storage shape, schema versioning, and retrieval integrity only.

## 2. Explicit non-responsibilities
It MUST NOT calculate market structure, interpret chart images, assign confidence, generate trading recommendations, authorize interaction, or decide whether an analysis is correct. It MUST NOT own the semantic definition of analysis fields; the producing domain owns those meanings.

## 3. Ownership and consumers
- **Owner:** Persistence domain; schema changes require its review and the owning analysis-domain contract owner.
- **Allowed consumers:** Analysis repository adapter and application services through the typed analysis repository contract.
- **Forbidden consumers:** UI/presentation code, chart/market-structure internals, and arbitrary modules issuing direct SQL.

## 4. Dependency policy
- **Allowed:** persistence-owned schema, migration, transaction, serialization, integrity and repository contracts; approved shared identifiers/time contracts.
- **Forbidden:** MT5 APIs, MQL5 bridge, broker/external market data, UI automation, OCR, chart/analysis implementation imports, network storage services not approved by an ADR, and cross-domain table access.
- Modular-monolith dependency direction is one-way; no circular imports or storage-layer callbacks into domain logic.

## 5. Input contract
Accept only a validated analysis aggregate from its owning domain, containing:
- stable immutable record ID;
- schema/contract version;
- analysis type and producer/rule version;
- source observation/evidence references;
- chart identity and timeframe context where applicable;
- event, capture, processing and persistence timestamps with distinct semantics;
- structured findings, status, confidence/uncertainty and abstention reason where supplied by the producer;
- provenance and correlation identifiers.

Unvalidated dictionaries, arbitrary object graphs, NaN/infinite numeric values, non-finite confidence, naive datetimes, and unresolved evidence references MUST be rejected at the boundary. The storage adapter MUST NOT silently invent missing semantic values.

## 6. Stored representation and invariants
- Store a typed, versioned record envelope; serialize domain payloads using an explicitly versioned schema and deterministic field mapping.
- Preserve producer-owned meaning and original values; do not normalize away distinctions such as provisional/confirmed/unknown.
- Store references to source evidence, not duplicate large screenshot payloads in the analysis row.
- Enforce unique stable IDs, required fields, foreign-key/reference integrity, and schema-version constraints.
- Record creation and update metadata separately; immutable analysis facts are append-only unless a separately approved correction/supersession model exists.
- Corrections create a linked superseding record with reason and provenance; they do not silently overwrite historical analysis.
- Do not persist broker credentials, account secrets, or unrelated personal data.

## 7. Outputs and query semantics
Repository operations return typed records or classified errors. Queries MUST be bounded, deterministic in ordering, parameterized, and scoped by explicit filters. A missing record is distinct from a corrupt record, unavailable database, and incompatible schema. Retrieval MUST validate schema version and required evidence references before exposing a record as integrity-verified.

## 8. Atomicity, consistency and concurrency
Each record write is atomic with its required metadata and reference rows. The transaction boundary is specified by PERSIST-TX-001. Concurrent creation of the same ID MUST resolve to a classified uniqueness conflict, never silent replacement. Readers MUST observe committed states only under the selected database isolation semantics.

## 9. Errors and uncertainty
Classify validation failure, duplicate identity, missing evidence reference, schema incompatibility, constraint violation, database unavailable, timeout/lock contention, disk-full/I/O failure, serialization failure, and integrity mismatch. Do not convert storage failure into an empty analysis or a successful write. Unknown commit outcome after connection/process failure MUST be reconciled by stable ID and integrity check before retry.

## 10. Security and privacy
Use parameterized SQL, least-privilege file permissions, approved database path containment, and redacted diagnostics. Do not log full analysis payloads or sensitive screenshot/OCR content by default. Export access and retention are governed by the approved privacy/retention policies; this file does not grant export permission.

## 11. State and lifecycle
The repository adapter owns database handles and transaction resources. Callers own input aggregates and MUST NOT mutate them during serialization. Returned values are immutable snapshots or defensive copies. Close connections deterministically; no hidden global connection or cross-thread sharing unless the adapter contract explicitly proves it safe.

## 12. Requirement and capability traceability
- **41-item requirement set:** Section 25 — data/evidence storage and time; especially schema, repository, integrity, migration, retention and timestamp requirements.
- **Normative acceptance:** CAP-DATA-001; supporting CAP-OPS-001 and CAP-VAL-001.
- **Contract:** CT-DATA-001 plus the owning domain's semantic analysis contract.
- The matrix requires stable identity, provenance, schema version, timestamps, integrity, atomicity and recovery. No additional CAP identifier is implied here.

## 13. Required verification
- Unit: schema mapping, validation, deterministic serialization, finite numeric values, aware timestamps, and immutability.
- Contract: round-trip and repository-port conformance; missing/corrupt/incompatible record distinctions.
- Integration: real database constraints, parameterized queries, foreign keys, transaction visibility and bounded queries.
- Fault: duplicate ID, disk full, lock contention, crash before/after commit, interrupted write and unknown commit reconciliation.
- Migration: representative prior schema upgrade and recovery path.
- Security/privacy: path escape, SQL injection payloads, unauthorized file access, and diagnostic redaction.
- Architecture: prohibit direct SQL from non-persistence domains and prohibit analysis logic in adapters.

## 14. Acceptance evidence
Require tested commit/build/configuration, schema and migration version, database engine/version, fixture hashes, test commands/results, fault-injection transcript, integrity report and independent reviewer. Unit or mock-only results cannot prove real database recovery.

## 15. Benchmark rubric
Review relevant practices from SQLAlchemy (transaction boundaries), Django (migration discipline), Pydantic (boundary validation), and CPython (explicit data semantics). These are review references, not a ranking or claim of equivalence.

## 16. Decision record
Database engine, encryption-at-rest, retention duration, data-volume limits, backup RPO/RTO and performance budgets remain OPEN until workload and data-governance decisions are approved. Do not invent thresholds.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.