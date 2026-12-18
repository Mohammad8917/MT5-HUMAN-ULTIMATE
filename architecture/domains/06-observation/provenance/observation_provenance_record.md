# Observation Provenance Record

**Specification ID:** OBS-PROV-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the minimum provenance record linking a derived visual observation to its original capture evidence and source context.

## Non-responsibilities
Does not own persistent database schema, define business meaning of observations, or prove correctness of OCR/analysis by provenance alone.

## Owner / consumers
Owner: 06-observation for provenance semantics. Consumers: 15-persistence, 08-chart, 10-market-structure, 11-intelligence and 18-validation through contracts.

## Allowed / forbidden dependencies
Allowed: stable evidence references and provenance contracts from 03-contracts; validated capture metadata. Forbidden: database schema ownership; provenance without source evidence; mutable references; raw secrets in metadata.

## Inputs / outputs
Inputs: capture ID/hash, source surface, target/process/window generation, capture time, dimensions/format, region, engine/version, observation ID and confidence/uncertainty. Output: immutable provenance record and integrity-verifiable reference.

## Contract
A provenance record must distinguish capture time, processing time and record time; retain timezone-aware timestamps; identify exact source evidence and transformation versions; and record whether a field was observed, normalized or inferred. A screenshot without machine-readable provenance is insufficient for Level 4 evidence. Hashes prove byte identity, not semantic correctness.

## Errors / uncertainty
Missing source hash, broken reference, inconsistent target generation, invalid timestamp or incomplete transformation lineage yields NOT PROVEN. No synthetic provenance is allowed.

## Security / privacy
Provenance metadata is minimized and access-controlled. Sensitive screenshot contents are referenced, not copied into logs. Hashing does not replace privacy/retention policy.

## State / concurrency
Records are immutable after publication except through explicit versioned correction that preserves original history. Concurrent writers use stable identifiers and conflict detection.

## Lifecycle
Provenance reference remains valid while the evidence is retained. Deletion/retention events must be auditable without falsely preserving deleted payloads.

## Traceability
Constitution §§6–10, 17, 22–24, 27–30, 40–41. CAP-VIS-001, CAP-OBS-002, CAP-DATA-001, CAP-VAL-001.

## Tests
Hash mismatch; missing evidence; altered bytes; source-generation mismatch; UTC serialization; observed/inferred distinction; broken reference; versioned correction; retention/deletion; duplicate IDs; audit lineage completeness.

## Acceptance
Requires end-to-end provenance reconstruction from stored evidence to observation and validation report. NOT PROVEN.

## Benchmark rubric
Compare trace context/provenance with OpenTelemetry Python, typed contracts with Pydantic and persistence evidence with SQLAlchemy only where applicable. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
