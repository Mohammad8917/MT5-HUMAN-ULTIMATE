# Confidence component model

**Specification ID:** INT-CONF-002  
**Domain owner:** 11-intelligence (Cross-Timeframe Synthesis and Abstention)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## 1. Single responsibility

Define separate confidence/quality dimensions for identity, evidence, anchors, event classification, timeframe analysis and synthesis.

## 2. Non-responsibilities

No screenshot/OCR implementation, chart geometry ownership, raw market-data extraction, market-structure rulebook ownership, native-tool catalog, drawing-object lifecycle, UI execution, authorization, trade recommendation or order execution. No MT5 Python API, MQL5 bridge, broker/external feed or hidden market data.

## 3. Owner and consumers

Owner: 11-intelligence. Allowed consumers: 06-observation, 08-chart, 09-market-data, 10-market-structure, 12-analysis-tools, 18-validation. Public immutable versioned contracts only. No private cross-domain imports or dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: evidence-backed observations from 09-market-data, versioned events from 10-market-structure, chart identity/viewport from 08-chart, verified catalog metadata from 12-analysis-tools where relevant, shared types from 03-contracts and explicitly approved calibration metadata. Forbidden: direct UI/OS calls, MT5/broker/network APIs, unverified indicators, other-domain internals and mutable global scoring/configuration state.

## 5. Inputs and outputs

Inputs: claim/interpretation ID, source observation/event IDs, timeframe and chart identity, evidence quality/freshness, rule/model version, known correlation groups, calibration dataset/version and missing/contradictory evidence. Outputs: immutable component-level confidence/independence/accounting record with method, assumptions, uncertainty, calibration status and provenance. Uncalibrated or unsupported inputs remain explicitly uncalibrated/unknown.

## 6. Contract and invariants

Capabilities: CAP-INTEL-002; CAP-INTEL-003; CAP-INTEL-004; CT-INTEL-001..004. Normative requirements: Advanced Market Structure and Multi-Timeframe Acceptance PH-01 confluence/confidence sections and PH-01 Capability Acceptance Matrix. Do not collapse component uncertainty into a single opaque confidence score.

Keep identity confidence, visual quality, anchor localization, classification confidence, per-timeframe confidence, synthesis confidence, tool suitability and post-action verification distinct. No naïve majority vote or arbitrary additive score. A numeric score is prohibited until its definition, calibration corpus, sample rationale, error cost and acceptance threshold are independently approved. Even a calibrated probability describes only the validated scope and must state calibration domain/version.

## 7. Errors and uncertainty

Represent uncalibrated model, distribution shift/OOD, missing provenance, correlated evidence, unknown independence, contradictory source, stale data, sample insufficiency and calibration drift. No fallback to a default score.

## 8. Security and privacy

Use only approved, privacy-reviewed evidence and calibration corpora. Redact account/personal information. No output authorizes UI interaction or trading.

## 9. State, concurrency and lifecycle

Calibration artifacts and model versions are immutable and content-addressed. Every result binds to exact model/rule/corpus versions. Concurrent evaluation must be deterministic within declared limits; updates create superseding records. No mutable global score state.

## 10. Traceability

Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix CAP-INTEL-002/004 and CAP-VAL-001; related CT-INTEL-004 and gates G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/property tests for component separation and correlation grouping; contract tests for confidence schemas; calibration tests on representative independently labeled corpus; holdout and OOD tests; drift and missing-data tests; negative tests proving uncalibrated outputs are not probabilities and no score is emitted before approval; correlation/duplicate-source tests; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/model/rule/corpus versions, dataset provenance and labeler agreement, sample size rationale, calibration/holdout methodology, exact commands/output, class-wise and condition-wise metrics, error costs, drift limits and independent review. Synthetic tests prove only bookkeeping. Numerical thresholds remain OPEN until formally approved.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit numeric semantics), Pydantic (typed result schemas), pytest (reproducible tests), and OpenTelemetry Python (lineage). This is a domain-specific quality rubric, not a global ranking claim.
