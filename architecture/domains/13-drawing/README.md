# Drawing Domain (13-drawing)

**Domain ID:** DOM-13-DRAWING  
**Owner:** Managed Drawing Semantics and Lifecycle  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with independent target evidence.

## Single responsibility

Own the semantics and lifecycle of system-managed MT5 chart drawings and analytical overlays: stable identity, ownership evidence, time/price anchors, styles, timeframe visibility, duplicate/clutter handling, monitoring, reconciliation, validity, revision history, correction/removal proposals and visual postconditions.

## Explicit non-responsibilities

- Native MT5 tool/indicator catalog, parameter definitions, availability and suitability belong to 12-analysis-tools.
- Chart identity, viewport, scale and coordinate transforms belong to 08-chart.
- Market-structure interpretation and MTF/confluence semantics belong to 10-market-structure and 11-intelligence.
- Screenshot/OCR and evidence capture belong to 06-observation.
- UI execution and post-action verification belong to 05-interaction; authorization and human confirmation policy belong to 14-safety.
- Persistence implementation belongs to 15-persistence.
- No MT5 Python API, MQL5 bridge, external market data, order actions or trading recommendations.

## Non-negotiable ownership invariants

- Ownership states are SYSTEM_OWNED, USER_OWNED and UNKNOWN.
- Only proven SYSTEM_OWNED objects may be changed or removed, and only after all other gates pass.
- USER_OWNED and UNKNOWN objects are immutable under every path, including cleanup, recovery, replacement, style changes and visibility changes.
- Visual similarity, name, color, position or shape alone cannot prove ownership.
- A drawing proposal is not authorization. Human confirmation and allowlisted UI interaction remain mandatory.
- Every state-changing action requires fresh precondition evidence and fresh post-action capture proving explicit postconditions. Input dispatch is not success.
- Pixel anchors are ephemeral and bound to chart identity/geometry generation. Durable anchors require validated time/price mapping.
- Source analysis, validity, ownership, UI presence, visibility and verification are separate state dimensions.
- No blind retry, toggle, automatic cleanup or forced redraw after an ambiguous outcome.

## Dependency direction

Consumes accepted descriptive proposals from 10/11, current chart identity/geometry from 08-chart, verified native tool metadata from 12-analysis-tools and fresh observations from 06-observation through public contracts. Publishes drawing identity/lifecycle/audit contracts to 05-interaction, 14-safety, 15-persistence, 17-presentation and 18-validation as appropriate. No private cross-domain imports or dependency cycles. Drawing owns instances; it does not own the native tool catalog or chart geometry.

## Normative traceability

Primary acceptance links: CAP-DRAW-001 and drawing/overlay portions of CAP-TOOLS-003. Related capabilities include CAP-INT-001/002, CAP-CHART-002 and CAP-DATA-001 where applicable. Governing sources: Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure and Multi-Timeframe Acceptance PH-01. Related contracts: CT-DRAW-001, CT-CHART-002 and CT-INT-003. Exact Section 41 clause-to-file-to-test-to-evidence mapping remains a central traceability-register obligation.

## Required validation

Test stable identity and ownership proof; USER_OWNED/UNKNOWN immutability; time/price anchor validity and geometry invalidation; creation/update/replacement/removal lifecycle; duplicate detection and false positives; timeframe visibility and deterministic color policy; semantic/timeframe color separation; clutter/readability; stale/expiry/invalidation/revalidation; reconciliation; cancellation/partial completion; audit/revision lineage; human confirmation; fresh post-action evidence and postconditions. Real supported MT5 chart objects and screenshots are mandatory for target claims. Mock-only evidence cannot prove actual UI behavior or ownership.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, pytest, SQLAlchemy and OpenTelemetry Python for explicit lifecycle semantics, typed immutable contracts, negative/fault testing, audit lineage and provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
