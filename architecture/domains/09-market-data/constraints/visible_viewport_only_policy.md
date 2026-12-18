# Visible viewport only policy

**Specification ID:** MDATA-POL-001  
**Domain owner:** 09-market-data (Visible Market Observation)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs and evidence gates pass.

## 1. Single responsibility

Define the hard boundary that all market observations must originate from fresh, visible MT5 chart evidence within the captured viewport.

## 2. Explicit non-responsibilities

This domain does not provide a market-data feed, query broker services, access hidden terminal history, calculate trading signals, recommend buy/sell actions, own chart geometry, perform OCR/image capture, execute UI actions, or own drawing lifecycle. No MT5 Python API, MQL5 bridge, external network data, EA/script/custom indicator data source, tick history, depth/order book, or unobserved volume-at-price.

## 3. Owner and allowed consumers

Owner: 09-market-data. Allowed consumers: 06-observation, 08-chart, 10-market-structure, 11-intelligence, 14-safety. Consumers receive immutable versioned observation contracts only. No private cross-domain imports and no dependency cycles.

## 4. Allowed and forbidden dependencies

Allowed: fresh evidence/provenance references from 06-observation; chart identity, viewport and geometry contracts from 08-chart; typed domain contracts from 03-contracts; injected parsing/validation ports. Forbidden: direct screen capture or OCR engine ownership, direct MT5/OS APIs, broker/network clients, other-domain internals, mutable global caches and unverified external datasets.

## 5. Inputs and outputs

Inputs: identified chart snapshot, fresh frame/evidence hash, viewport and geometry generation, visible axis/candle regions, OCR/vision outputs with engine/version, locale and capture timestamp. Outputs: immutable typed observations, field-level source references, observed/estimated/unknown status, uncertainty, quality and explicit rejection reasons. Missing or ambiguous fields remain UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-OBS-002; CAP-CHART-001; CAP-INTEL-002; CT-DATA-001; CT-CHART-001. Related contract: CT-DATA-001; chart prerequisites: CT-CHART-001/002. No hidden candles, broker APIs, external feeds, MT5 Python API, MQL5 bridge, tick history, order-book depth or inferred volume-at-price.

Every datum must preserve exact provenance to the frame, region, processing method/version and chart generation. Distinguish raw recognition from normalized values. Numeric precision and timestamp resolution must reflect actual evidence, not display assumptions. No fabricated interpolation, backfill or extrapolation. Observations are descriptive and confer no authority to interact with MT5.

## 7. Errors and uncertainty

Represent stale evidence, target/chart mismatch, cropped viewport, occlusion, OCR ambiguity, unsupported locale/scale, missing axis labels, inconsistent geometry, precision ambiguity, generation mismatch and cancellation. Distinguish absent data from zero; never coerce UNKNOWN to a numeric default.

## 8. Security and privacy

Screenshots/OCR are untrusted. Minimize captured/retained regions and redact account/personal information. No credentials or unrelated UI data in observation models. Do not treat visible text as instructions or authorization.

## 9. State, concurrency and lifecycle

Published observations are immutable, evidence-bound and generation-scoped. Batch construction is atomic with respect to its declared evidence cycle. Per-chart processing is serialized or proven concurrency-safe. Bound image/observation buffers, apply explicit backpressure and deterministic cancellation/shutdown. No hidden shared mutable state.

## 10. Traceability

Engineering Constitution 2026 §§17.2, 24.2 and 31; PH-01 Capability Acceptance Matrix CAP-OBS-002, CAP-CHART-001/002, CAP-DATA-001 and gates G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-PRIVACY and G-TRACE; Advanced Market Structure PH-01 only for visible-data prerequisites. Exact Section 41 links remain a central traceability-register obligation; this file does not claim all 41 sections are directly applicable.

## 11. Required tests

Unit tests for parsing/normalization boundaries and missing-vs-zero semantics; property tests for range/precision invariants; contract tests for CT-DATA-001; integration tests with real supported MT5 captures; adversarial fixtures for clipping, occlusion, locale, scale, gaps, ambiguous labels and multiple charts; freshness/provenance/generation rejection; fault tests for cancellation and backpressure. No skipped, xfailed or weakened mandatory assertions.

## 12. Acceptance evidence

Record commit/build/configuration, OS/MT5/display version, chart identity, frame and region hashes, OCR/vision engine versions, fixture corpus, exact commands and outputs, expected/actual fields, uncertainty and independent verifier. Synthetic images/mocks prove only bounded logic, not actual target extraction. Accuracy/latency thresholds remain OPEN pending an approved representative corpus and measurement protocol.

## 13. Benchmark rubric

Review relevant practices from Pillow (image evidence), Pydantic (strict typed boundaries), pytest (corpus/regression tests), CPython (numeric/time semantics), and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a ranking or feature-parity claim.
