# Terminal Snapshot Contract

**Specification ID:** TERM-CTR-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the immutable, versioned domain contract that represents one coherent observation of a selected MT5 terminal instance and its visible runtime context.

## Non-responsibilities
Does not capture pixels, inspect OS process internals, authenticate broker identity, expose hidden market data, decide chart semantics, persist snapshots or authorize UI actions.

## Ownership and dependencies
Owner: 07-terminal. Producers: terminal discovery/identity, metadata and state services in this domain. Consumers: 06-observation, 08-chart, 16-application, 15-persistence and 18-validation. Depends only on public contracts from 03-contracts and evidence references from 06-observation. No concrete platform, database, OCR or UI dependencies.

## Contract shape
A snapshot includes:
- schema_version and stable snapshot_id;
- terminal_instance_id and terminal_generation_id;
- process_identity_ref and window_identity_ref;
- executable/product identity disposition;
- terminal build/version/locale metadata references;
- broker/server identity observations, each with source and uncertainty;
- runtime and readiness states;
- broker connection state as a separately typed observation;
- source evidence ID/hash, capture timestamp and freshness verdict;
- observation policy/version and correlation reference;
- explicit missing/unknown/conflicting fields and reason codes.

Sensitive account/login data is excluded by default. Optional data must be absent or explicitly UNKNOWN, never filled with guessed values.

## Consistency rules
- All identity references must belong to the same terminal generation.
- Process and window references must be bound to the same observed instance; mismatches invalidate the snapshot.
- Metadata must state whether it came from executable metadata, terminal UI, configuration or another approved source.
- No field may imply broker authentication or connection health beyond the evidence source.
- Snapshot schema evolution is additive only when compatibility is proven; breaking changes require a new major schema version and migration policy.
- Snapshot is immutable after publication. Corrections produce a superseding snapshot with provenance.

## Errors
Reject malformed IDs, unsupported schema versions, impossible generation combinations, evidence hash mismatch and inconsistent source timestamps. Missing optional fields remain UNKNOWN. A failed validation cannot produce a publishable snapshot.

## Security and privacy
Minimize collected identifiers; do not include credentials, tokens, full account numbers or secrets. Apply access control, retention and redaction policy to evidence references. A snapshot is not a credential container.

## Concurrency and lifecycle
Snapshot creation is atomic over one generation and one evidence context. Concurrent observations receive distinct IDs. Consumers may compare snapshots but must not mutate them. Retention is owned by 15-persistence through a port.

## Traceability
Primary: CAP-OBS-001 (terminal/process/window identity; shared acceptance boundary with 04-platform). Supporting: CAP-OBS-002, CAP-VIS-001, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. Contracts: CT-WIN-001, CT-ENG-001. Normative links: Engineering Constitution 2026 §§2–4, 6–10, 17, 22–24, 27–30, 40–41; PH-01 Capability Acceptance Matrix §§1–3. Exact 41-section IDs remain to be resolved centrally.

## Required tests
Schema validation; missing/unknown fields; identity-generation mismatch; evidence hash mismatch; concurrent snapshot creation; serialization round-trip; compatibility/version tests; redaction tests; immutable publication; superseding snapshot provenance. Integration tests must combine real Windows identity and fresh MT5 UI evidence.

## Acceptance evidence
Contract test report, schema compatibility report, real target snapshot corpus with hashes, privacy review and independent traceability evidence. Acceptance NOT PROVEN.

## Benchmark rubric
Use Pydantic for strict model boundaries, CPython for immutable data semantics, pytest for contract/compatibility tests and OpenTelemetry Python for correlation metadata. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.