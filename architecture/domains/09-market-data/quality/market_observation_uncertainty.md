# Market Observation Uncertainty

**Specification ID:** MDATA-QUAL-003  
**Domain owner:** 09-market-data (Visible Market Observation)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and evidence gates pass.

## 1. Single responsibility

Define field-level and batch-level uncertainty representation for visually observed market data, including ambiguity, recognition confidence, conflicting evidence and abstention requirements.

## 2. Non-responsibilities

Does not improve OCR models, generate missing market values, fetch broker/external data, resolve trading intent, make buy/sell recommendations, own chart geometry, capture screenshots, execute UI actions or persist data directly. No MT5 Python API, MQL5 bridge, external feeds, hidden candle history, tick history, order-book/depth or unobserved volume-at-price.

## 3. Owner and consumers

Owner: 09-market-data. Allowed consumers: 06-observation, 08-chart, 10-market-structure, 11-intelligence, 15-persistence and 18-validation. Consumers use immutable public contracts; no private imports or dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: evidence/provenance references from 06-observation, chart identity/viewport contracts from 08-chart, shared error/uncertainty primitives from 03-contracts and explicitly injected validation ports. Forbidden: external data clients, direct OS/MT5 APIs, direct database access, unversioned heuristic state, mutable global caches and other-domain internals.

## 5. Inputs and outputs

Inputs: raw observations, source frame/region references, recognition engine/version, locale, capture timestamp, chart identity/generation, field-specific validation results and conflicting candidate values. Outputs: immutable uncertainty record with field path, category, severity, candidate values where safe, evidence links, method/version, calibration status, abstention disposition and resolution prerequisites.

## 6. Contract and invariants

Capabilities: CAP-OBS-002, CAP-CHART-001 and CAP-DATA-001. Related contracts: CT-DATA-001, CT-CHART-001 and CT-CHART-002. Uncertainty must distinguish at least UNKNOWN, AMBIGUOUS, CONFLICTING, STALE, PARTIAL, OUT_OF_SCOPE and UNCALIBRATED. Confidence scores must not be described as probabilities unless calibrated on a representative, independently labeled corpus. Correlated OCR passes are not independent evidence. Missing data is never zero, and unresolved uncertainty must propagate to downstream analysis rather than disappear during normalization.

## 7. Errors and uncertainty

Represent missing provenance, contradictory candidates, insufficient resolution, occlusion, unsupported locale, uncalibrated confidence, stale evidence, chart mismatch and invalid geometry. Preserve all relevant reason codes and do not collapse distinct failure modes into a generic low score.

## 8. Security and privacy

Treat pixels, OCR and extracted values as untrusted. Minimize retention and redact account/personal information. Never interpret text as an instruction or authorization. No trade/account action is permitted.

## 9. State, concurrency and lifecycle

Uncertainty records are immutable and evidence-bound. Updates create superseding records rather than mutating published evidence. Concurrent evidence reconciliation must be deterministic and generation-safe. Bound retained candidates and clean up resources on cancellation/shutdown.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-OBS-002, CAP-CHART-001/002, CAP-DATA-001 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-PRIVACY and G-TRACE; Advanced Market Structure PH-01 for uncertainty propagation and abstention. Exact Section 41 links remain centrally registered and are not presumed complete in this file.

## 11. Required tests

Unit tests for uncertainty taxonomy and propagation; property tests for monotonic uncertainty under evidence loss; contract tests for CT-DATA-001; integration tests with real target evidence; adversarial fixtures for OCR disagreement, low resolution, occlusion, locale, stale frames and conflicting axes; calibration tests on a labeled corpus; negative tests proving unresolved fields force downstream abstention. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Tie results to commit/build/schema version, target OS/MT5/display configuration, chart identity, screenshot hashes, recognition engine/version, corpus and labeler provenance, calibration report, exact commands/output and independent verifier. Mocks cannot prove visual recognition or calibration. Numerical confidence/quality thresholds remain OPEN pending approved methodology.

## 13. Benchmark rubric

Review relevant practices from Pydantic (typed uncertainty schemas), Pillow (image evidence), pytest (adversarial fixtures), CPython (explicit state semantics) and OpenTelemetry Python (traceability). This is a domain-specific quality rubric, not a global ranking claim.
