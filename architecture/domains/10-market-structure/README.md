# Market Structure Domain (10-market-structure)

**Domain ID:** DOM-10-MARKET-STRUCTURE  
**Owner:** Descriptive Market Structure Rulebook  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass with independent evidence.

## Single responsibility

Own the versioned, deterministic descriptive rulebook for visible market-structure interpretation: swings, trend/range states, BOS/CHoCH, breakouts, levels, liquidity references/sweep candidates, pattern candidates, dealing ranges, premium/discount and OB/FVG/supply-demand candidate zones. Every output must be traceable to fresh visible observations and explicit rules.

## Explicit non-responsibilities

This domain does not capture screenshots/OCR, own chart identity/geometry, acquire broker/external data, read hidden candles/ticks/order-book depth, own native tool inventory, manage drawing objects, execute UI input, authorize actions, or provide trading recommendations. No buy/sell, entry/exit, position sizing, stop-loss/profit-target or guaranteed prediction. No MT5 Python API or MQL5 bridge.

## Rulebook invariants

- Every analytical definition is deterministic, explicit, testable and versioned.
- Every event/zone includes timeframe, chart identity, source evidence, anchor references, confirmation status, uncertainty and invalidation/expiry semantics.
- Provisional candidates remain provisional until their exact confirmation requirements are visibly satisfied.
- No look-ahead: future candles cannot be assumed for historical confirmation.
- Wick-only and close-confirmed breaks are distinct.
- BOS and CHoCH reference a known prior structure state and an exact swing/level.
- Liquidity labels describe visible candidate references/sweeps only; no claim about resting orders, stop orders or institutional intent.
- OB/FVG/supply-demand zones are rule-defined candidates, not proof of institutional positions.
- Premium/discount is descriptive only and requires a validated, explicit dealing range.
- Conflicting evidence is preserved; no naïve majority voting or uncalibrated additive confluence score.
- Missing, stale, contradictory, occluded or out-of-scope evidence yields UNKNOWN/ABSTAIN.

## Dependency direction

Consumes fresh visible observations from 09-market-data and chart identity/geometry/time-price anchors from 08-chart through public contracts. Publishes descriptive events/candidates for 11-intelligence and, through approved contracts, 13-drawing and 18-validation. No private cross-domain imports or dependency cycles. Drawing owns object lifecycle; Chart Engine owns geometry; Interaction owns authorized UI execution and post-action verification.

## Normative acceptance

Governing sources: Engineering Constitution 2026 (including Sections 32 and 41), Advanced Market Structure and Multi-Timeframe Acceptance PH-01, and Capability Acceptance Matrix PH-01. Primary specialized capability: CAP-INTEL-002. Related capabilities include CAP-INTEL-003/004 and CAP-TOOLS-003 for multi-timeframe synthesis, confluence and overlays; these remain independently mandatory where applicable. Related contract: CT-INTEL-002. Exact requirement-to-file-to-test-to-evidence mapping must be maintained in the central traceability register; generic section references do not prove complete coverage of all 41 requirements.

## Required validation

The independently labeled corpus must cover symbols, timeframes, market regimes, MT5 themes/locales, zoom/DPI, gaps, ambiguous structures and negative examples. Test swing confirmation/no-look-ahead; BOS/CHoCH and wick/close semantics; false breaks; liquidity sweeps; level tolerance/retests/role reversal; OB/FVG boundaries, mitigation and invalidation; dealing-range and premium/discount edges; correlated/conflicting evidence; out-of-domain abstention; deterministic rule replay and version compatibility. Report false positives, false negatives and abstention separately. Real supported MT5 visual evidence is required for target claims.

## Safety and output policy

All results are descriptive. No recommendation, prediction, order action or execution authority is permitted. A candidate or analysis result is not authorization to draw. Any drawing proposal must pass verified tool availability, ownership protection, human confirmation and fresh post-action verification in the owning domains.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, pytest and OpenTelemetry Python for deterministic rule semantics, typed contracts, regression/property testing and provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
