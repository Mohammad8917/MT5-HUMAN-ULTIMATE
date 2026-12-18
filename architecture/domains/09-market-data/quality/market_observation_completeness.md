# Market Observation Completeness

**Specification ID:** MDATA-QUAL-002  
**Domain owner:** 09-market-data (Visible Market Observation)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and evidence gates pass.

## 1. Single responsibility

Define completeness semantics for a batch of visible market observations, including required/optional fields, partial records, missing regions and completeness reporting without fabricating data.

## 2. Non-responsibilities

Does not acquire external market data, fill gaps from broker APIs, reconstruct hidden candles, infer unobserved values, calculate market structure, recommend trades, own chart geometry, capture screenshots, execute UI actions or persist records directly. No MT5 Python API, MQL5 bridge, external feeds, tick history, order-book/depth or unobserved volume-at-price.

## 3. Owner and consumers

Owner: 09-market-data. Allowed consumers: 06-observation, 08-chart, 10-market-structure, 11-intelligence, 15-persistence and 18-validation. Consumers use immutable public contracts only; no private imports or cycles.

## 4. Allowed and forbidden dependencies

Allowed: observation evidence/provenance from 06-observation, chart identity/viewport contracts from 08-chart, shared typed contracts from 03-contracts and explicit validation ports. Forbidden: external data clients, direct OS/MT5 APIs, direct database access, OCR-engine ownership, other-domain internals and mutable global state.

## 5. Inputs and outputs

Inputs: declared observation schema/version, chart identity, evidence cycle, field-level observation records, expected visible regions/fields and freshness verdict. Outputs: immutable completeness report with present/missing/unknown/not-applicable field sets, coverage rationale, source references and blockers. A field is not complete merely because a default was inserted.

## 6. Contract and invariants

Capabilities: CAP-OBS-002 and CAP-DATA-001. Related contract: CT-DATA-001; chart prerequisites: CT-CHART-001/002. Completeness is measured against the actually observable scope of the captured viewport, not against a presumed full market-data history. Missing and unreadable values remain explicit. A partial batch may be usable only when the downstream consumer's contract explicitly permits that exact partiality; otherwise the consumer must abstain.

No aggregate completeness percentage may conceal a missing mandatory field, stale evidence, conflicting chart identity or absent provenance. Completeness status is not an accuracy claim and never upgrades NOT PROVEN to PASS.

## 7. Errors and uncertainty

Represent schema mismatch, unknown required field, missing evidence reference, stale frame, mixed chart generations, conflicting values, unobservable region and unsupported field semantics. Report exact missing/unknown reasons; do not silently downgrade required fields to optional.

## 8. Security and privacy

Treat image/OCR records as untrusted. Minimize retained evidence, redact account/personal information and enforce approved retention/access controls. No data completeness result authorizes interaction or trading.

## 9. State, concurrency and lifecycle

Completeness reports are immutable and tied to a single batch ID, schema version, chart identity and evidence generation. Concurrent assembly must be deterministic and reject mixed generations. Bound batch sizes; cancellation/shutdown and resource cleanup are explicit.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-OBS-002, CAP-DATA-001 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-PRIVACY and G-TRACE; Advanced Market Structure PH-01 for downstream evidence sufficiency. Exact Section 41 links remain a central traceability-register obligation; no blanket mapping is claimed.

## 11. Required tests

Unit tests for required/optional/unknown distinctions; property tests for deterministic completeness aggregation; contract tests for CT-DATA-001; integration tests with partial real MT5 captures; fixtures for clipped/occluded regions, missing labels, stale frames, conflicting values, mixed chart generations and schema evolution; negative tests proving missing values are never default-filled and mandatory gaps block consumers. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/schema version, target OS/MT5/display configuration, chart identity, evidence/frame hashes, visible scope, fixture corpus, exact test commands/output, expected/actual completeness and independent verifier. Synthetic fixtures prove only aggregation semantics. Thresholds remain OPEN pending approved target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from Pydantic (schema validation), pytest (deterministic edge cases), CPython (explicit state semantics), SQLAlchemy (transactional batch consistency where applicable) and OpenTelemetry Python (provenance). This is a quality rubric, not a ranking claim.
