# Evidence hash integrity

**Specification ID:** PERSIST-INT-001  
**Domain owner:** 15-persistence (Durable Storage and Evidence Integrity)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable data-integrity, privacy and recovery gates pass.

## 1. Single responsibility

Define cryptographic integrity and provenance binding for persisted screenshots, observations and derived evidence artifacts.

## 2. Non-responsibilities

No domain decision logic, chart/market interpretation, screenshot/OCR implementation, UI execution, authorization, native tool catalog or safety policy ownership. No MT5 Python API, MQL5 bridge, broker/external market data or order execution. Persistence must not bypass owning-domain contracts or safety/retention policies.

## 3. Owner and consumers

Owner: 15-persistence. Allowed consumers: 06-observation, 09-market-data, 10-market-structure, 11-intelligence, 18-validation. Public repository/storage contracts only; no private cross-domain imports or dependency cycles. Domain owners define semantics; persistence stores and retrieves validated records without reinterpreting them.

## 4. Allowed and forbidden dependencies

Allowed: versioned contracts from 03-contracts and owning domains, secure configuration from 02, platform filesystem/database adapters from 04, privacy/redaction rules from 14-safety and explicit migration/transaction ports. Forbidden: direct imports of domain internals, unvalidated arbitrary dictionaries, UI/MT5 APIs, external data feeds, mutable global connections and storage-layer business decisions.

## 5. Inputs and outputs

Inputs: typed immutable records, schema version, stable identifiers, source/evidence references, integrity metadata, retention classification and transaction scope. Outputs: durable repository result, content hash/integrity status, migration/recovery outcome and structured storage errors. Invalid or unverifiable records are rejected, not silently repaired.

## 6. Contract and invariants

Capabilities: CAP-OBS-002; CAP-DATA-001; CAP-INTEL-002; CAP-VAL-001; CT-DATA-001. Related contracts: CT-DATA-001 and CT-ENG-001; owning-domain contracts apply for drawing/analysis/audit records. Normative sources: Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix. Every evidence artifact must bind content hash, source identity, timestamp and transformation lineage; mismatch is rejected.

Use explicit transaction boundaries and parameterized queries. Distinguish append-only evidence from mutable operational indexes. Schema evolution is versioned and backward/forward compatibility is explicit. Hashes bind exact bytes and canonical serialization rules. Atomicity, durability, integrity and recovery semantics must be testable. Never silently drop, overwrite or fabricate evidence. Privacy/retention policy from 14-safety is mandatory.

## 7. Errors and uncertainty

Represent disk full, permission denied, corruption, hash mismatch, schema mismatch, migration conflict, lock timeout, partial write, interrupted transaction, backup failure, retention denial and cancellation. Preserve exact cause and recovery state; no success claim after partial persistence.

## 8. Security and privacy

Apply least-privilege filesystem/database permissions, parameterized queries, encryption where required by approved policy, secret redaction, data minimization and retention/deletion rules. Never store credentials or unredacted sensitive screenshots by default. Storage paths must be contained and protected against traversal/symlink attacks.

## 9. State, concurrency and lifecycle

Connection/session ownership is explicit. Transactions have bounded duration and isolation semantics. Concurrent writes use documented locking/serialization and conflict handling. Resource cleanup is deterministic. Recovery after crash must detect incomplete writes and preserve integrity. No hidden global mutable connection or unbounded queue.

## 10. Traceability

Engineering Constitution 2026 §§7, 25, 40 and 41; PH-01 Capability Acceptance Matrix CAP-DATA-001, CAP-OPS-001 and CAP-VAL-001 as applicable; related CT-DATA-001, CT-ENG-001 and CT-VAL-001; gates G-PROVENANCE, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/contract tests for serialization/schema and hash semantics; integration tests against actual database/filesystem; crash/fault injection at each write boundary; corruption/hash mismatch; concurrent writers/locks; disk full/permission errors; migration rollback/restore; retention/redaction; path traversal/symlink; atomic write/rotation; backup/restore; resource cleanup and independent validation. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, schema and migration version, database/filesystem backend, fixture/artifact hashes, exact commands/output, expected/actual integrity/recovery result, fault-injection logs, retention/redaction checks and independent reviewer. Mocks prove repository logic only; real backend tests are mandatory. Throughput/latency/retention thresholds remain OPEN pending target workload and approval.

## 13. Benchmark rubric

Review relevant practices from SQLite (transaction/integrity semantics), SQLAlchemy (repository/transaction boundaries), Pydantic (typed serialization), pytest (fault-injection tests) and OpenTelemetry Python (traceability). This is a domain-specific quality rubric, not a global ranking claim.
