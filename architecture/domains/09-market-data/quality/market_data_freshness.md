# Market observation freshness

**Specification ID:** MDATA-QUAL-001  
**Domain owner:** 09-market-data (Visible Market Observation)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and evidence gates pass.

## 1. Single responsibility

Define freshness assessment for visible market observations relative to capture time, frame age and chart identity generation.

## 2. Non-responsibilities

No market-data feed, broker metadata lookup, hidden history, trading signal, recommendation, chart geometry ownership, screen capture/OCR implementation, UI interaction, drawing lifecycle or persistence implementation. No MT5 Python API, MQL5 bridge, external network data, tick history, order book/depth or unobserved volume-at-price.

## 3. Owner and consumers

Owner: 09-market-data. Allowed consumers: 06-observation, 08-chart, 10-market-structure, 11-intelligence, 14-safety. Public immutable contracts only; no private imports or cycles.

## 4. Allowed and forbidden dependencies

Allowed: 06-observation evidence/provenance, 08-chart chart identity/geometry/viewport contracts, 03-contracts shared primitives and injected validation ports. Forbidden: direct OS/MT5 APIs, external feeds, direct database access, OCR-engine ownership, other-domain internals and mutable global state.

## 5. Inputs and outputs

Inputs: fresh identified chart snapshot, frame/region evidence references, visible label/candle regions, geometry/scale metadata, locale, observation time and recognition engine/version. Outputs: immutable field-level values with units, precision, raw text where appropriate, normalized representation, provenance, uncertainty and observed/estimated/unknown status. Unverifiable inputs yield UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-OBS-002; CAP-CHART-001; CAP-INTEL-002; CAP-OPS-001; CT-DATA-001. Related contract: CT-DATA-001; chart geometry prerequisite: CT-CHART-002. Stale or unverifiable evidence is rejected for current analysis; freshness thresholds require approved workload evidence.

Never collapse missing, unreadable, occluded or stale data into zero/default values. Keep raw observed text separate from normalized interpretation. All precision, resolution and timestamps must be bounded by the actual display evidence. No interpolation/extrapolation unless a separately versioned and validated rule explicitly permits it and labels the result as estimated.

## 7. Errors and uncertainty

Represent stale capture, chart mismatch, OCR ambiguity, locale mismatch, rounding ambiguity, unsupported notation, clipped labels, inconsistent scale, non-finite numeric values and cancellation. Preserve source evidence and the reason a field is uncertain.

## 8. Security and privacy

Treat chart pixels/text as untrusted. Minimize retained evidence and redact account/personal information. No credentials or unrelated UI details in models/logs. Observations never authorize an interaction or trading action.

## 9. State, concurrency and lifecycle

Models are immutable and tied to a single evidence cycle and chart generation. Concurrent updates must not mix incompatible observations. Cache lifetime cannot exceed evidence freshness; invalidation on chart/viewport changes is mandatory. Buffers are bounded and shutdown/cancellation deterministic.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-OBS-002, CAP-CHART-001/002, CAP-DATA-001 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-PRIVACY and G-TRACE; Advanced Market Structure PH-01 for visible-data prerequisites. Exact Section 41 mapping remains centrally governed and is not asserted wholesale here.

## 11. Required tests

Unit tests for parsing, precision, time and missing-field semantics; property tests for numeric/time invariants; contract tests for CT-DATA-001; integration tests on supported real MT5 captures; fixtures for locale, rounding, clipped labels, gaps, ambiguous scales and stale frames; property/fault tests for freshness and generation invalidation. Negative tests must prove unknown data is not coerced. No silent skips or weakened tests.

## 12. Acceptance evidence

Tie evidence to exact commit/build/configuration, OS/MT5/display version, chart identity, screenshot hashes, region references, OCR/vision version, corpus version, commands/results and independent verifier. Mocks cannot prove target display semantics. Precision/freshness thresholds remain OPEN until representative corpus, workload and approval exist.

## 13. Benchmark rubric

Review relevant practices from CPython (numeric/time correctness), Pydantic (strict data models), Pillow (image evidence), pytest (boundary/property testing) and OpenTelemetry Python (provenance). This is a quality rubric, not a global ranking claim.
