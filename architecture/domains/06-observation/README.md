# Observation

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: capture، پردازش تصویر، OCR، provenance و ساخت شواهد بصری. ممنوع: استنتاج داده پنهان یا تصمیم تحلیلی بازار.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.


## Domain ownership
06-observation owns the evidence-facing observation pipeline: capture request semantics, frame validation/freshness/deduplication, image quality and resource gates, normalized observation regions, OCR interpretation boundaries, provenance and processing lineage, stream lifecycle and consistency checks. 04-platform owns OS capture primitives; 07-terminal owns terminal identity; 08-chart owns chart identity/geometry; 09-market-data and 10-market-structure own no hidden-data extraction; 15-persistence owns durable storage.

## Non-negotiable invariants
- Evidence comes only from the visible MT5 UI and explicitly approved platform capture surfaces.
- No MT5 Python API, MQL5 bridge, external market-data feed, hidden candles, tick history, order book or volume-at-price inference.
- A screenshot is not automatically a valid observation: source identity, freshness, integrity, region, processing lineage and uncertainty must be explicit.
- OCR output is an observation, not ground truth. Missing, unreadable, conflicting or low-quality fields remain UNKNOWN.
- Confidence is not a calibrated probability unless independently calibrated evidence exists.
- Frame buffers and image processing are bounded; dropped/coalesced frames are observable.
- Derived observations retain source evidence IDs, coordinate convention, engine/version and transformation lineage.

## Dependency policy
Allowed: public contracts from 03-contracts; platform capture metadata from 04-platform; terminal identity from 07-terminal; chart geometry contracts from 08-chart; persistence ports from 15-persistence. Forbidden: direct OS APIs; domain logic imports from other domains; market-data/network APIs; trading recommendations; direct storage schema access; unbounded buffers or mutable global OCR configuration.

## Traceability
Primary: CAP-OBS-002 fresh visual capture and CAP-VIS-001 image assessment/OCR/visual observations. Related: CAP-OBS-001 target identity prerequisite, CAP-CHART-001/002 for chart/geometry consumers, CAP-DATA-001 evidence persistence, CAP-OPS-001 lifecycle, CAP-QUAL-001 and CAP-VAL-001. Constitution §§2, 4–10, 17, 22–24, 27–30, 40–41; Advanced PH-01 §§4, 6, 8–10. This README is not a complete 41-section traceability matrix.

## Validation
Require valid/invalid/corrupt/stale/ambiguous frames; locale/theme/DPI variations; OCR abstention; confidence calibration; provenance integrity; resource limits; backpressure; shutdown and failure injection. Real Windows/MT5 evidence is mandatory for target compatibility. Mocked tests prove contracts only.

## Benchmark method
Compare image handling with Pillow, runtime/resource behavior with CPython, deterministic environments with uv, tests with pytest, and provenance/telemetry with OpenTelemetry Python where applicable. This is a domain-specific review rubric, not a ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. Release BLOCKED until all applicable CAP gates pass.
