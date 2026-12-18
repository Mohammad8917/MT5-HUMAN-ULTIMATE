# Transaction Boundary Policy

- **Specification ID:** PERSIST-TX-001
- **File:** `architecture/domains/15-persistence/transactions/transaction_boundary_policy.md`
- **Domain owner:** 15-persistence
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## 1. Single responsibility
Define ownership, scope, commit/rollback semantics and failure handling for persistence transactions. It governs database transaction boundaries only; it does not claim atomicity across independent filesystems, processes or external systems.

## 2. Explicit non-responsibilities
No domain decision-making, business workflow orchestration, UI action execution, evidence capture, market analysis, retry policy for non-idempotent operations, or distributed transaction coordinator. Domain services define the unit of business work; persistence defines how its database writes are made atomic.

## 3. Ownership and consumers
- **Owner:** Persistence domain; each repository adapter owns its database transaction implementation.
- **Allowed consumers:** Application services and repository adapters through explicit unit-of-work/transaction contracts.
- **Forbidden consumers:** Presentation/domain code issuing raw BEGIN/COMMIT/ROLLBACK or sharing connection handles across unrelated workflows.

## 4. Dependency policy
Allowed: database driver/adapter, persistence-owned repositories, schema constraints, migration and error taxonomy. Forbidden: MT5 APIs, MQL5 bridge, external market-data services, UI/OCR/chart logic, domain-private imports, and implicit global connections. Concrete database wiring belongs in the composition root.

## 5. Transaction scope
- A transaction MUST cover the smallest complete set of database mutations that must succeed or fail together to preserve a named invariant.
- Transaction boundaries MUST be explicit in the repository/application contract and documented per operation.
- No transaction may remain open across user interaction, screenshot capture, network/process waits, long-running analysis or arbitrary callbacks.
- Read-only operations should use explicit consistent-read semantics where required; do not hold locks longer than necessary.
- Nested transaction behavior (savepoint, join-existing or reject) MUST be explicit; accidental nested BEGIN is forbidden.
- Database handles and cursors are scoped to the owning transaction/session and cannot escape their lifetime.

## 6. Commit and rollback semantics
- Commit success is reported only after the database confirms commit under the selected durability settings.
- On a known pre-commit failure, rollback the complete transaction and report the original classified failure.
- If commit outcome is unknown due to process/connection failure, do not report either success or definite rollback. Reconcile using stable operation/record IDs and persisted invariants before retry.
- Rollback failure is separately recorded and escalated; it must not mask the initiating exception.
- No success response may be emitted before commit confirmation and required integrity checks.
- Database durability assumptions (journal mode, synchronous setting, filesystem behavior) must be declared and tested for the selected adapter.

## 7. Idempotency and retries
- Retry only operations with an explicit idempotency key and documented replay semantics.
- A uniqueness constraint or operation ledger must prevent duplicate effects where retry is allowed.
- Do not retry non-idempotent writes after an unknown commit outcome until reconciliation determines the committed state.
- Retry count, backoff and timeout remain explicit policy parameters; no hidden infinite retry.
- UI interaction is never part of a database retry and must never be replayed as a persistence recovery action.

## 8. Cross-resource consistency
A DB transaction cannot atomically commit an unrelated screenshot file by assumption. For DB-plus-file workflows, use an explicit staged artifact protocol and durable state machine with reconciliation, as defined by the evidence storage model. Expose pending/orphan/failed states and preserve evidence for review; do not claim exactly-once or distributed atomicity without a proven protocol.

## 9. Concurrency and isolation
Document selected isolation/locking behavior and actual adapter guarantees. Concurrent writers must be protected by constraints and deterministic conflict handling. Lock contention/timeouts are classified, bounded and observable. Never rely on the GIL for transaction safety or shared connection correctness. Connections are not shared across threads/tasks unless the concrete driver contract and tests explicitly allow it.

## 10. Errors and failure handling
Classify begin failure, constraint conflict, deadlock/lock timeout, statement failure, disk full/I/O failure, commit failure, rollback failure, connection loss, cancellation and unknown commit outcome. Preserve causal error details without exposing SQL parameters or secrets. Cancellation before commit triggers rollback; cancellation after commit request may produce UNKNOWN and requires reconciliation.

## 11. Security and privacy
Use parameterized statements, least-privilege database access, protected database files, bounded transaction duration and redacted errors. Transaction logs record operation IDs, durations and outcome classification, not raw sensitive payloads or credentials. No transaction boundary grants authorization to export or delete data; those remain governed by their own policies.

## 12. Lifecycle and state ownership
A transaction has one explicit owner and terminal state: COMMITTED, ROLLED_BACK or UNKNOWN_PENDING_RECONCILIATION. It cannot be reused after terminal completion. Context-managed cleanup is required; close/rollback failures are observable. Shutdown stops admission of new transactions, waits only within bounded policy, and records unresolved outcomes.

## 13. Requirement and capability traceability
- **41-item requirement set:** Section 25 — explicit transactions, partial-write detection, crash recovery and persistence integrity.
- **Normative acceptance:** CAP-DATA-001 and CAP-OPS-001; supporting CAP-VAL-001.
- **Constitution:** Section 25.2 requires explicit SQLite transactions, timeout, foreign-key enforcement and managed lifecycle.
- **Contract:** CT-DATA-001; repository-specific operation contracts define which writes share a transaction.
- No transaction guarantees beyond the selected adapter and tested durability configuration are implied.

## 14. Required verification
- Unit: transaction state machine, ownership, nested-scope policy and error mapping.
- Integration: actual selected database adapter, commit visibility, rollback atomicity, foreign keys and isolation/locking behavior.
- Fault injection: process termination before/during/after commit, disk full, lock contention, connection loss, rollback failure and cancellation.
- Concurrency: competing inserts/updates, readers during writes and connection ownership under supported execution model.
- Idempotency: duplicate operation key and unknown-commit reconciliation.
- Cross-resource: staged evidence crash points and orphan reconciliation; prove no false atomicity claim.
- Security: SQL injection, sensitive parameter redaction and database path/access controls.

## 15. Acceptance evidence
Require commit, DB engine/driver versions, transaction/durability settings, operation matrix, exact test results, crash/fault transcripts, reconciliation report and independent adapter-level review. In-memory DB or mocked transactions cannot prove target SQLite/file durability.

## 16. Benchmark rubric
Review SQLAlchemy transaction/unit-of-work semantics, Django transaction management, SQLite documented locking/durability behavior and pytest fault-injection design. References are not a ranking claim.

## 17. Open decisions
Database journal/durability settings, busy timeout, maximum transaction duration, concurrency limits and backup/recovery objectives remain OPEN until selected-adapter testing and workload measurement.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.