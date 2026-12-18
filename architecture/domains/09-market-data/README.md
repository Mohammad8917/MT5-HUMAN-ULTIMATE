# Market Data Domain (09-market-data)

**Domain ID:** DOM-09-MARKET-DATA  
**Owner:** Visible Market Observation  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and target-runtime gates pass.

## Single responsibility

Extract, normalize, validate and publish structured observations that are actually visible in the approved MT5 chart viewport. Preserve field-level provenance, freshness, precision, completeness and uncertainty. This domain consumes capture/OCR evidence and chart identity/geometry contracts; it does not own those upstream mechanisms.

## Hard source boundary

The only current-scope market-data source is fresh, provenance-linked visual evidence from the approved MT5 UI. This domain MUST NOT use MT5 Python API, MQL5 bridge, broker APIs, external market feeds, websites, news/calendar services, hidden terminal history, unseen candles, tick history, order-book/depth data, or volume-at-price that is not visibly available and independently validated. Missing or unreadable values remain UNKNOWN; they are never synthesized or backfilled.

## Explicit non-responsibilities

No chart geometry ownership (08-chart), screenshot/OCR engine ownership (06-observation), market-structure interpretation (10-market-structure), MTF synthesis (11-intelligence), drawing lifecycle (13-drawing), UI interaction (05-interaction), or persistence implementation (15-persistence). No trading recommendation or buy/sell decision.

## Public responsibility groups

- **Constraints:** visible viewport only.
- **Extraction:** visible candle, price-axis and time-axis observations.
- **Models:** coherent observation batch, observed candle and observed price level.
- **Precision:** price and time-axis resolution semantics.
- **Quality:** freshness, completeness and uncertainty.

All published models must be immutable, versioned, field-level traceable and scoped to one chart identity/evidence generation. Raw observations must remain distinguishable from normalized interpretations and estimates.

## Dependency direction

Allowed upstream contracts: 06-observation evidence/provenance and 08-chart chart identity/geometry/viewport, plus shared types from 03-contracts. Allowed downstream consumers include 10-market-structure, 11-intelligence, 15-persistence and 18-validation through public contracts only. No private cross-domain imports, direct OS/MT5 API calls, external network data or dependency cycles.

## Safety and evidence invariants

- Every value must trace to a frame/region, chart identity, capture time, recognition method/version and compatible geometry generation.
- Freshness, completeness and uncertainty are independent dimensions; none can be collapsed into an overall green status.
- Confidence is not probability unless calibrated on a representative independently labeled corpus.
- Axis labels are not automatically candle prices; displayed time labels do not establish every bar timestamp.
- No inference outside the visible viewport; no fabricated interpolation or extrapolation.
- Unknown, stale, contradictory, partial or out-of-scope evidence propagates downstream and requires abstention where mandatory.
- Observation results never authorize chart actions or trading.

## Normative traceability

Primary requirements: visible observation and data provenance under the Engineering Constitution 2026 and PH-01 Capability Acceptance Matrix. Relevant capability links include CAP-OBS-002, CAP-CHART-001/002 and CAP-DATA-001; downstream specialized CAPs consume these as prerequisites only. CT-DATA-001 is the primary market-observation contract. Exact 41-section links must be maintained in the central traceability register; no blanket coverage claim is made here.

## Required verification

Unit/property tests for parsing, precision and missing-value semantics; contract tests for CT-DATA-001; integration tests against real supported MT5 captures; adversarial visual corpus for locale, occlusion, scale, gaps, ambiguous labels and multiple charts; freshness/provenance/generation rejection; uncertainty propagation; concurrency, backpressure and lifecycle tests. Acceptance evidence must identify exact commit/build/configuration, target environment, evidence hashes, commands and actual outputs. Mock-only evidence cannot establish target-runtime acceptance.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, Pillow, pytest and OpenTelemetry Python for numeric/time semantics, strict contracts, image evidence, deterministic corpus testing and provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
