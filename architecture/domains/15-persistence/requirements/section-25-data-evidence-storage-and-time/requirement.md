# Section 25 data, evidence storage and time requirement

**Specification ID:** PERSIST-REQ-025  
**Domain owner:** 15-persistence (Durable Storage and Evidence Integrity)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable data-integrity, privacy and recovery gates pass.

## 1. Single responsibility

Trace Section 25 storage, evidence integrity, temporal and retention obligations to persistence contracts, tests and target evidence.

## 2. Non-responsibilities

No domain decision logic, chart/market interpretation, screenshot/OCR implementation, UI execution, authorization, native tool catalog or safety policy ownership. No MT5 Python API, MQL5 bridge, broker/external market data or order execution. Persistence must not bypass owning-domain contracts or safety/retention policies.

## 3. Owner and consumers

Owner: 15-persistence. Allowed consumers: 06-observation, 09-market-data, 14-safety, 18-validation. Public repository/storage contracts only; no private cross-domain imports or dependency cycles. Domain owners define semantics; persistence stores and retrieves validated records without reinterpreting them.

## 4. Allowed and forbidden dependencies

Allowed: versioned contracts from 03-contracts and owning domains, secure configuration from 02, platform filesystem/database adapters from 04, privacy/redaction rules from 14-safety and explicit migration/transaction ports. Forbidden: direct imports of domain internals, unvalidated arbitrary dictionaries, UI/MT5 APIs, external data feeds, mutable global connections and storage-layer business decisions.

## 5. Inputs and outputs

Inputs: typed immutable records, schema version, stable IDs, source/evidence references, integrity metadata, timestamps, retention classification and explicit transaction/query scope. Outputs: durable record references, typed repository results, integrity/lineage metadata and classified storage errors. Invalid or unverifiable records are rejected, not silently repaired.

## 6. Contract and invariants

Capabilities: CAP-DATA-001; CAP-OBS-002; CAP-OPS-001; CAP-VAL-001; CT-DATA-001; CT-ENG-001. Related contract: CT-DATA-001; owning-domain contracts apply for analysis/evidence records. Normative sources: Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix. Trace Section 25 storage, evidence integrity, temporal and retention obligations to persistence contracts, tests and target evidence.

Use explicit schema versions and canonical serialization for hashes. Timestamps are timezone-aware and stored canonically in UTC; original source timezone/offset and display context are preserved where relevant. Evidence and published analysis records are immutable; corrections create superseding records. Referential integrity must prevent dangling evidence references. Retention/deletion follows 14-safety. Persistence cannot infer missing data, reinterpret domain semantics or convert NOT PROVEN to PASS.

## 7. Errors and uncertainty

Represent schema mismatch, serialization failure, invalid timestamp, hash mismatch, missing evidence reference, referential integrity violation, duplicate ID, corruption, permission denied, transaction conflict and cancellation. Preserve exact causes and reject partial/corrupt records.

## 8. Security and privacy

Apply least-privilege storage permissions, parameterized queries, path containment, redaction and purpose-limited retention. Never store secrets or unredacted sensitive screenshots by default. Access to evidence is audited; export is separately authorized.

## 9. State, concurrency and lifecycle

Storage models are versioned and immutable. Transactions and foreign-key/reference consistency are explicit. Concurrent writes use documented locking/conflict rules. Connection/session lifecycle is deterministic. Migration and backup/restore preserve hash/provenance semantics. No hidden global connection.

## 10. Traceability

Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DATA-001, CAP-OBS-002, CAP-OPS-001 and CAP-VAL-001 as applicable; related CT-DATA-001 and CT-VAL-001; gates G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Schema/serialization round-trip and version compatibility; timezone-aware timestamp validation; hash integrity and canonical bytes; immutable/supersession semantics; referential integrity; missing/duplicate IDs; transaction rollback; concurrent writers; crash recovery; backup/restore; retention/deletion holds; redaction/privacy; corruption and path traversal; real backend integration and independent validation. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, backend/schema version, record IDs, evidence hashes, source lineage, timestamp/timezone metadata, exact commands/output, expected/actual integrity and query behavior, fault-injection logs, privacy checks and independent reviewer. Mocks prove model logic only; actual backend integration is required. Performance/retention thresholds remain OPEN pending target workload and approval.

## 13. Benchmark rubric

Review relevant practices from SQLite (integrity/transaction semantics), SQLAlchemy (schema/repository design), Pydantic (typed serialization), pytest (contract/fault testing) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
