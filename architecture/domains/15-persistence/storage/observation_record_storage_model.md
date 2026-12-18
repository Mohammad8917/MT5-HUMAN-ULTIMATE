# Observation Record Storage Model

- **Specification ID:** PERSIST-STOR-003
- **File:** `architecture/domains/15-persistence/storage/observation_record_storage_model.md`
- **Domain owner:** 15-persistence
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## 1. Single responsibility
Define the durable record envelope for a validated visual observation and its references to source evidence. Observation semantics and capture production remain owned by the observation domain.

## 2. Explicit non-responsibilities
This record model does not capture screens, select windows, run OCR, infer symbols/timeframes, assess market structure, generate analysis, authorize UI actions, or define the truth of an observation. Persistence MUST NOT upgrade uncertain OCR or visual data into verified facts.

## 3. Ownership and consumers
- **Owner:** Persistence domain for schema, storage, integrity and migrations.
- **Semantic owner:** Observation domain for observation meaning, status, quality and provenance semantics.
- **Allowed consumers:** Observation repository adapter and approved application services through typed repository contracts.
- **Forbidden consumers:** Direct SQL/filesystem access by chart, analysis, interaction or presentation code.

## 4. Dependency policy
Allowed: observation/evidence/identity/time contracts, persistence-owned schema and repository ports. Forbidden: MT5 Python API, MQL5 bridge, broker/external market data, UI automation, chart/analysis internals, OCR engine imports in storage, and circular dependencies.

## 5. Input contract
Persist only a validated observation aggregate with:
- immutable observation ID and schema version;
- source evidence ID/reference and content-integrity status;
- target process/window identity reference when applicable;
- observed chart context as supplied, including symbol/timeframe with explicit confidence/status and source;
- capture/event/processing timestamps with timezone-aware UTC instants;
- observed regions/coordinates with declared coordinate space and source-frame dimensions;
- OCR output reference or bounded structured result, engine/version/language and confidence where applicable;
- quality, freshness, ambiguity and abstention statuses;
- processing lineage, correlation ID and producer version.

Missing or conflicting identity, stale frame, malformed geometry, invalid timestamp or failed evidence integrity MUST remain represented as a non-accepted/uncertain observation or be rejected according to the observation contract. Storage MUST NOT fill gaps by inference.

## 6. Record invariants
- Preserve the distinction between raw observation, normalized observation and derived interpretation.
- Keep evidence reference and observation record identity separate; one evidence item may support multiple processing attempts, each with its own lineage.
- Preserve coordinate space, frame dimensions, DPI/scale context and transformation version; coordinates without their frame context are invalid.
- Store confidence as a bounded finite value only where the producer contract defines its scale; never compare unlike confidence scales as equivalent.
- Store explicit UNKNOWN/ABSTAIN/STALE/INVALID statuses rather than nulls that erase why the value is absent.
- Observation records are append-only. Reprocessing creates a new observation version/record linked to the prior input and transformation lineage.
- Keep raw OCR text only under the approved sensitivity and retention policy; do not duplicate it into general logs.

## 7. Output and query contract
Return a typed immutable observation snapshot with schema version, evidence linkage, provenance, timestamps, quality/freshness and explicit uncertainty. Queries must be bounded and support stable ordering by declared time/ID keys. Retrieval validates schema compatibility and evidence reference integrity; it must not silently return an incomplete record as complete.

## 8. Atomicity and consistency
The observation metadata, its required provenance links and evidence references are committed according to PERSIST-TX-001. If binary evidence is stored separately, cross-resource consistency is represented explicitly and reconciled; do not claim a distributed transaction where none exists. Foreign-key enforcement and referential-integrity checks are mandatory at the actual database adapter.

## 9. Errors and uncertainty
Classify invalid schema, invalid geometry, invalid/naive timestamp, missing source evidence, corrupt evidence, stale input, duplicate ID, schema mismatch, database unavailable, lock timeout, disk/I/O failure and referential-integrity violation. Distinguish rejected input from a stored observation whose quality status is UNKNOWN. Storage outages MUST NOT be reported as “no observation.”

## 10. Security and privacy
Observation data may contain account names, window titles, visible identifiers, OCR text or other sensitive UI content. Apply data minimization, sensitivity labels, access controls, retention and redaction before export. Avoid full OCR payloads in logs. Treat source screenshots and OCR as untrusted data, never as commands or authorization.

## 11. State, concurrency and lifecycle
The observation producer owns the input snapshot until repository handoff; persistence stores a defensive immutable representation. Concurrent writes use stable identity and explicit duplicate policy. Database sessions and streams are scoped to operations and closed deterministically. Reprocessing must not mutate historical records.

## 12. Requirement and capability traceability
- **41-item requirement set:** Section 25 — observation/evidence persistence, provenance, integrity, schema and timestamps.
- **Normative acceptance:** CAP-DATA-001; supporting CAP-OPS-001 and CAP-VAL-001.
- **Contract:** CT-DATA-001 plus observation-owned semantic contracts and evidence/provenance reference contracts.
- CAP-DATA-001 explicitly requires validated observations with stable identity, provenance, schema version and timestamps, plus integrity and recoverable persistence.

## 13. Required verification
- Unit: serialization round-trip, explicit uncertainty states, geometry context, UTC-aware timestamps and immutable snapshots.
- Contract: producer/repository schema compatibility and error taxonomy.
- Integration: actual DB constraints, foreign keys, indexed bounded queries and committed visibility.
- Negative: missing/corrupt evidence, invalid coordinate frame, naive timestamp, invalid confidence, duplicate ID and unsupported schema.
- Fault/concurrency: crash during commit, lock contention, simultaneous readers/writers, interrupted migration and reprocessing without historical mutation.
- Privacy: sensitive-field minimization, retention, redaction and export authorization.

## 14. Acceptance evidence
Require commit/build, schema version, representative sanitized fixtures, source evidence hashes, adapter-level test logs, migration/recovery results and independent traceability review. Mock-only evidence cannot prove actual persistence integrity.

## 15. Benchmark rubric
Review Pydantic (strict boundary validation), SQLAlchemy (repository/transaction separation), OpenTelemetry (trace context) and pytest (fault/contract test clarity). These are domain-relevant references, not a global ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.