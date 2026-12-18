# OCR Observation Semantics

**Specification ID:** OBS-OCR-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the semantic shape and epistemic status of OCR-derived observations, including raw text, normalized candidates, confidence and uncertainty.

## Non-responsibilities
Does not treat OCR as ground truth, decide chart identity alone, infer hidden values, or make trading/market conclusions.

## Owner / consumers
Owner: 06-observation. Consumers: 08-chart, 10-market-structure and 11-intelligence only through typed observation contracts; 15-persistence stores references and lineage.

## Allowed / forbidden dependencies
Allowed: validated frame/region, OCR engine adapter and versioned normalization rules. Forbidden: external market feeds; hidden terminal data; unversioned heuristic completion; direct dependence on downstream market-analysis internals.

## Inputs / outputs
Inputs: frame/evidence ID, region, OCR engine/version, language profile, raw recognition output and preprocessing lineage. Outputs: immutable observation candidates and status OBSERVED, AMBIGUOUS, UNREADABLE, NOT_PRESENT or UNKNOWN.

## Contract
Each observation records raw text, normalized candidate (if any), bounding region, source frame/hash, capture time, engine/model/config version, preprocessing lineage, confidence semantics and ambiguity reasons. Normalization never overwrites raw text. Inference is represented separately from direct OCR. Confidence remains heuristic/ordinal until calibrated on an independent labeled corpus.

## Errors / uncertainty
Empty OCR, contradictory candidates, clipped text, low quality, unsupported language or out-of-region boxes remain explicit. No fallback to previous frame or remembered symbol/timeframe.

## Security / privacy
Treat text as untrusted. Escape control characters, protect logs from injection and minimize sensitive UI text retention.

## State / concurrency
Observations are immutable and source-bound. Engine config is instance-scoped; results cannot be rebound to a different frame.

## Lifecycle
Observation validity follows evidence retention and freshness policy. Derived normalized values reference the exact source observation and rule version.

## Traceability
Constitution §§6–10, 17, 22–24, 27–30, 40–41. CAP-VIS-001, CAP-CHART-001; CAP-OBS-002 source; CAP-DATA-001 persistence.

## Tests
Raw/normalized distinction; ambiguous symbol; conflicting OCR; unreadable field; out-of-bounds box; stale source; unsupported language; heuristic vs observed separation; confidence calibration; serialization preserves UNKNOWN; no prior-frame fallback.

## Acceptance
Requires independently labeled MT5 UI corpus, per-field metrics, calibration report and downstream abstention tests. Numeric thresholds OPEN. NOT PROVEN.

## Benchmark rubric
Compare typed data validation with Pydantic and OCR image processing with Pillow; test methodology with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
