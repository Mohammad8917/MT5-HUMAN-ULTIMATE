# Chart Identity Evidence

**Specification ID:** CHART-ID-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Specify the evidence bundle and confidence/uncertainty semantics required to support a chart identity claim.

## Non-responsibilities
Does not make the chart identity decision itself, implement OCR/image recognition, provide market data or infer hidden chart content.

## Owner and consumers
Owner: 08-chart. Producers: chart identity recognition and verification. Consumers: chart identity, chart snapshot, 10-market-structure and 18-validation. Depends on 06-observation evidence and 07-terminal identity. Forbidden: direct capture APIs, MT5 Python API, MQL5 bridge, external data and unversioned heuristic state.

## Evidence bundle
ChartIdentityEvidence includes source evidence ID/hash, terminal and window generation, candidate chart region, plot/toolbar/tab context, visible symbol text and raw OCR region, visible timeframe text and raw OCR region, chart-tab/active-state cues, subwindow exclusion cues, detection model/rule version, capture timestamp, locale, field-level confidence semantics and ambiguity reasons.

Each cue records whether it is directly observed, derived from image processing or inferred by a versioned rule. The bundle preserves source-to-claim traceability.

## Evidence rules
- At least two independent cue classes should support identity where the layout provides them; correlated OCR fragments do not count as independent evidence.
- A symbol string alone is insufficient to identify a chart instance when multiple charts show the same symbol.
- A timeframe string alone is insufficient to identify a chart instance.
- If the active tab cue cannot be established, the active chart remains ambiguous.
- Confidence is not probability unless calibrated on a representative corpus.
- Missing/occluded cues reduce evidence quality and must not be replaced with cached prior values.
- Evidence from separate captures cannot be merged unless generation, chart identity and temporal coherence are proven.

## Errors and uncertainty
No evidence, conflicting cues, low-resolution image, unsupported locale, crop mismatch, stale generation and OCR disagreement produce explicit incomplete/ambiguous status.

## Security and privacy
Retain only necessary chart-region evidence; redact unrelated account or personal UI regions. Raw screenshots follow 06-observation privacy/retention policy.

## State and lifecycle
Immutable evidence bundle tied to exact capture. New capture creates a new bundle. Any layout/window/terminal generation change invalidates current-use eligibility.

## Traceability
CAP-CHART-001 and CAP-VIS-001 primary; supporting CAP-OBS-002 and CAP-CHART-002. Contracts CT-CHART-001, CT-VIS-001 and CT-VIS-002. Constitution §§17.2, 24.2 and 31; Chart Analysis Traceability mapping. Exact 41-section IDs remain central-register work.

## Tests and acceptance
Test same-symbol multiple charts, tab ambiguity, timeframe OCR confusion, locale/theme/DPI changes, cropped evidence, stale frame and independent-cue accounting. Use a labeled real-MT5 corpus and independent validation. Acceptance NOT PROVEN.

## Benchmark rubric
Compare image evidence processing with Pillow, schema validation with Pydantic, corpus testing with pytest and lineage with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.