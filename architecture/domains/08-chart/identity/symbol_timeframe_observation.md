# Symbol and Timeframe Observation

**Specification ID:** CHART-ID-003  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define how the visible symbol and timeframe labels of one identified chart are observed, normalized and reported with provenance and uncertainty.

## Non-responsibilities
Does not switch symbols/timeframes, query broker metadata, infer symbol aliases, read hidden historical data, or decide which timeframe is analytically appropriate.

## Owner and dependencies
Owner: 08-chart. Consumers: chart snapshot, 10-market-structure, 11-intelligence, 13-drawing and 18-validation. Depends on verified chart identity and 06-observation OCR evidence. Forbidden: MT5 Python API, MQL5 bridge, broker API, external market data, direct OS calls and trading recommendation logic.

## Observation contract
SymbolTimeframeObservation contains chart identity/generation, raw symbol label, normalized symbol label if unambiguous, raw timeframe label, normalized timeframe enum/text if recognized, source evidence ID/hash, OCR region references, locale, engine/version, confidence scale, observation time, freshness and per-field status.

Symbol and timeframe fields are independently nullable/UNKNOWN. One field passing does not promote the other.

## Rules
- Preserve broker-specific suffixes and punctuation exactly in raw symbol text; normalization must not strip meaningful characters without a reviewed mapping.
- Do not assume common aliases or standard symbol spelling.
- Recognize only explicitly supported timeframe labels; unknown labels remain UNKNOWN.
- A label from a toolbar or another chart pane must not be attributed to the selected chart.
- Cached symbol/timeframe values expire on chart tab change, terminal generation change, layout change or freshness failure.
- Conflicting observations remain CONFLICTING; no majority vote across correlated OCR passes.
- Observation is descriptive only and does not authorize symbol/timeframe switching.

## Errors and uncertainty
OCR ambiguity, truncated labels, locale mismatch, overlapping panes, unsupported timeframe notation and stale chart identity produce explicit field-level uncertainty.

## Security and privacy
Capture only necessary label regions where possible. Do not retain account identifiers or unrelated UI text. Treat all visible labels as untrusted.

## State and concurrency
Immutable per evidence cycle. Symbol and timeframe values carry independent provenance. Concurrent observations are never merged without evidence that they belong to the same chart generation and capture context.

## Traceability
CAP-CHART-001 primary; supporting CAP-VIS-001 and CAP-OBS-002; CAP-CHART-002 for downstream mapping context. Contracts CT-CHART-001, CT-VIS-001 and CT-VIS-002. Constitution §§17.2, 24.2 and 31; Chart Analysis Traceability mapping. Exact 41-section IDs to be resolved centrally.

## Tests and acceptance
Test broker suffixes, punctuation, non-Latin locale, timeframe abbreviations, similar labels, multiple charts, tab switches, stale cache, OCR disagreement and field-level UNKNOWN behavior. Real MT5 fixtures required for supported notation claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare OCR evidence handling with Pillow, strict normalization boundaries with Pydantic and labeled fixture testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.