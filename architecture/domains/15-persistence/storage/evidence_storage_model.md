# Evidence Storage Model

- **Specification ID:** PERSIST-STOR-002
- **File:** `architecture/domains/15-persistence/storage/evidence_storage_model.md`
- **Domain owner:** 15-persistence
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## 1. Single responsibility
Specify durable storage of binary or externally materialized evidence artifacts and their metadata/reference records, including content integrity and lifecycle linkage. It does not define how evidence is captured or interpreted.

## 2. Explicit non-responsibilities
No screenshot capture, OCR, visual classification, analysis, chart identity inference, authorization, UI interaction, or trading decision. No ownership claim over the semantic meaning of evidence; source domains define it.

## 3. Ownership and consumers
- **Owner:** Persistence domain for storage mechanics and integrity metadata.
- **Allowed consumers:** Observation, analysis, interaction-verification and validation domains through evidence repository contracts.
- **Forbidden consumers:** Direct filesystem/database access from presentation or domain internals; unapproved export clients.

## 4. Dependency policy
Allowed dependencies are approved evidence-reference/provenance contracts, persistence storage primitives, cryptographic hash implementation selected by security policy, and filesystem adapter contracts. Forbidden dependencies include MT5 APIs, MQL5 bridge, broker/external data, OCR/chart logic, UI, arbitrary cloud/network stores, and domain-private implementation imports.

## 5. Evidence input contract
A storage request MUST include a stable evidence ID, media/content type, byte stream or immutable staged artifact, declared byte length, cryptographic digest algorithm and expected digest when supplied, source/window identity reference where applicable, capture timestamp, dimensions/format for images, producer/pipeline version, provenance reference, sensitivity classification, and retention class. Validate all metadata against actual bytes. Never trust a filename, MIME label, extension or client-supplied digest without recomputation.

## 6. Storage model
- Store large binary payloads as bounded artifacts; store searchable metadata and references separately.
- Use opaque generated storage keys; never use untrusted names as filesystem paths.
- Keep evidence ID, content digest, storage key, byte length, media type, schema version, provenance, capture time, creation time, sensitivity and retention class in a versioned metadata record.
- Deduplication, if enabled, MUST not collapse distinct evidence identities or erase provenance; content-addressing is an implementation choice requiring privacy and collision analysis.
- Evidence is immutable after commit. Redaction, transcoding or correction creates a new artifact with parent/supersedes linkage, transformation identity, reason and new digest.
- A database reference and file artifact MUST have a detectable consistency state. Orphan files and dangling metadata references are discoverable and repairable through an explicit reconciliation process.
- Never store credentials, access tokens or unrelated account secrets in evidence artifacts.

## 7. Integrity and atomicity
Compute the configured digest from the stored bytes and verify it on read according to the integrity policy. A successful metadata insert alone is not proof that the artifact exists or is intact. Use a staged-write/commit protocol: write to a unique temporary object, flush as required by the adapter, verify length and digest, atomically publish where the platform supports it, then commit metadata/reference state. If cross-resource atomicity cannot be guaranteed, expose an explicit PENDING/COMMITTED/ORPHANED/INTEGRITY_FAILED reconciliation state; never report false success.

## 8. Output contract
Return an immutable evidence reference containing ID, media type, byte length, digest algorithm/value, schema version, provenance reference, capture timestamp, storage state and verification result. A read returns bytes only after path containment, access control, length and digest checks. Distinguish NOT_FOUND, ACCESS_DENIED, CORRUPT, MISSING_BLOB, METADATA_MISMATCH and STORAGE_UNAVAILABLE.

## 9. Resource limits and failure handling
Enforce approved maximum artifact size, bounded streaming, timeouts, disk-space handling and cancellation. Limits must be configuration-governed and measured; this specification does not invent numeric ceilings. Partial upload/write is never exposed as committed evidence. On crash, reconciliation must identify temporary files, orphan blobs and dangling metadata without deleting ambiguous artifacts automatically.

## 10. Security and privacy
Treat all image bytes and metadata as untrusted. Prevent path traversal, symlink escape, race conditions and unauthorized reads. Apply least privilege, approved encryption/access controls, sensitivity-aware redaction, audit of access/export/deletion, and retention enforcement. Logs contain IDs and classified errors, not raw image bytes, OCR text, secrets or absolute sensitive paths. No evidence is exported without separate authorization.

## 11. State, concurrency and lifecycle
Each write owns its temporary artifact and cleanup token. Concurrent writes for one evidence ID must use deterministic conflict handling and cannot overwrite committed content. Readers see only published committed artifacts. File handles/streams close on success, failure and cancellation. Recovery must be idempotent and preserve ambiguous evidence for review.

## 12. Requirement and capability traceability
- **41-item requirement set:** Section 25 — evidence storage, integrity, privacy, retention, recovery and time.
- **Normative acceptance:** CAP-DATA-001; supporting CAP-OPS-001 and CAP-VAL-001.
- **Contract:** CT-DATA-001 and the evidence-reference/provenance contracts owned by the producing domains.
- Required matrix assertions include hash verification on read, orphan/dangling-reference detection, atomicity/partial-write recovery and privacy/retention controls.

## 13. Required verification
- Unit: digest calculation, metadata validation, state transitions and immutable references.
- Integration: write/read round-trip, atomic publication, DB/blob consistency and bounded streaming.
- Negative: forged digest, byte-length mismatch, path traversal, symlink escape, duplicate ID, unauthorized read/export and malformed media metadata.
- Fault: process crash at each staging/metadata/publish boundary, disk full, partial write, cancellation, permission loss and corrupted blob.
- Recovery: detect and classify orphan/temp/dangling states; prove no ambiguous artifact is silently deleted.
- Security/privacy: access-control, redaction, audit and retention tests using synthetic sensitive fixtures.

## 14. Acceptance evidence
Require exact commit, storage adapter/platform, digest algorithm, fixture hashes, test outputs, crash-point matrix, orphan reconciliation report, access-control evidence and independent validation. A mocked filesystem is not evidence of target filesystem atomicity or crash durability.

## 15. Benchmark rubric
Review relevant practices from SQLAlchemy (metadata/transaction separation), Pillow (image-format boundary validation), OpenTelemetry (provenance context), and Django (storage abstraction discipline). These are reference practices, not a ranking claim.

## 16. Open decisions
Digest algorithm, encryption mechanism, maximum artifact size, storage backend, retention period, backup objectives and deletion schedule require explicit security/data-governance decisions and target measurements. No defaults may silently become policy.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.