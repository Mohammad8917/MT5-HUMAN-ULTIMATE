# Backup and restore policy

**Specification ID:** PERSIST-REC-001  
**Domain owner:** 15-persistence (Durable Storage and Evidence Integrity)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable data-integrity, privacy and recovery gates pass.

## 1. Single responsibility

Define backup consistency, integrity validation, restore procedure and recovery-point evidence for persisted records.

## 2. Non-responsibilities

No domain decision logic, chart/market interpretation, screenshot/OCR implementation, UI execution, authorization, native tool catalog or safety policy ownership. No MT5 Python API, MQL5 bridge, broker/external market data or order execution. Persistence must not bypass owning-domain contracts or safety/retention policies.

## 3. Owner and consumers

Owner: 15-persistence. Allowed consumers: 02-configuration, 04-platform, 14-safety, 18-validation. Public repository/storage contracts only; no private cross-domain imports or dependency cycles. Domain owners define semantics; persistence stores/retrieves validated records without reinterpreting them.

## 4. Allowed and forbidden dependencies

Allowed: versioned contracts from 03-contracts and owning domains, secure configuration from 02, platform filesystem/database adapters from 04, privacy/redaction rules from 14-safety and explicit transaction/migration ports. Forbidden: direct imports of domain internals, unvalidated arbitrary dictionaries, UI/MT5 APIs, external data feeds, mutable global connections and storage-layer business decisions.

## 5. Inputs and outputs

Inputs: typed immutable domain records, stable IDs, schema version, source/evidence references, integrity metadata, retention classification and explicit transaction/query scope. Outputs: typed repository result, persisted record reference, integrity/lineage metadata and classified storage errors. Invalid or unverifiable records are rejected, not silently repaired.

## 6. Contract and invariants

Capabilities: CAP-DATA-001; CAP-OPS-001; CAP-VAL-001; CT-DATA-001; CT-ENG-001. Related contract: CT-DATA-001; owning-domain contracts apply for analysis/evidence records. Normative sources: Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix. A backup is not valid until integrity and restore tests pass; restore must preserve provenance and schema compatibility.

Repository ports must define create/read/query/update/supersede/delete semantics explicitly; append-only evidence and immutable accepted records cannot be overwritten. Query filters and ordering are deterministic. Pagination/bounds prevent unbounded reads. Transaction boundaries and isolation are explicit. Schema evolution and compatibility are versioned. Persistence cannot change acceptance verdicts, infer missing values or hide failures. Privacy and retention policy is mandatory.

## 7. Errors and uncertainty

Represent not found, duplicate ID, schema mismatch, serialization failure, integrity/hash mismatch, permission denied, lock timeout, transaction conflict, disk full, corruption and cancellation. Preserve exact causes; no partial success result without explicit partial status.

## 8. Security and privacy

Use parameterized queries, least-privilege storage access, path containment, redaction and purpose-limited retention. Never store secrets or unredacted sensitive screenshots by default. Access to evidence is audited. No direct external export.

## 9. State, concurrency and lifecycle

Repository sessions/connections are explicitly owned and bounded. Transactions use documented isolation/locking; concurrent updates detect conflicts. Immutable records are superseded, not mutated. Resource cleanup is deterministic; recovery detects incomplete transactions. No hidden global connection.

## 10. Traceability

Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DATA-001, CAP-OPS-001 and CAP-VAL-001 as applicable; related CT-DATA-001 and CT-VAL-001; gates G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Contract tests for repository port semantics; schema/serialization round-trip; duplicate/missing IDs; deterministic query/pagination; concurrent writer/conflict; transaction rollback; crash recovery; hash/provenance integrity; retention/redaction; permission/path traversal; backup/restore; migration compatibility; independent backend integration tests. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, backend/schema version, record IDs, evidence hashes, transaction/query scope, exact commands/output, expected/actual persistence and integrity result, fault-injection logs, privacy checks and independent reviewer. Mocks prove port behavior only; actual backend integration is required. Performance thresholds remain OPEN pending target workload.

## 13. Benchmark rubric

Review relevant practices from SQLite (integrity/transaction semantics), SQLAlchemy (repository/transaction boundaries), Pydantic (typed serialization), pytest (contract/fault testing) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
