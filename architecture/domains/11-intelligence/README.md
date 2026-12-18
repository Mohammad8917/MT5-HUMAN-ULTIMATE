# Intelligence Domain (11-intelligence)

**Domain ID:** DOM-11-INTELLIGENCE  
**Owner:** Cross-Timeframe Synthesis and Abstention  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## Single responsibility

Own the cross-timeframe synthesis of independently validated descriptive market-structure results, correlation-aware evidence confluence, conflict and alternative interpretation handling, component-level confidence/uncertainty, analysis lifecycle and explicit abstention/no-conclusion behavior. Publish reproducible descriptive reports with complete provenance.

## Explicit non-responsibilities

This domain does not capture screenshots/OCR, own chart identity/geometry, extract raw market observations, define the market-structure rulebook, inventory native tools, own drawing objects, execute UI actions, authorize sensitive actions, or provide trading recommendations. No buy/sell, entry/exit, position sizing, stop-loss/profit-target or guaranteed prediction. No MT5 Python API, MQL5 bridge, broker/external feed or hidden market data.

## Core invariants

- Each timeframe is captured, identified, freshness-checked and analyzed independently before synthesis.
- Timeframe roles and sets are configurable and evidence-driven; no universal hard-coded H4/H1/M15 combination.
- Higher/lower timeframe agreement is never forced. Conflicts, missing evidence and incomparable captures remain explicit.
- Separate observations, derived events, interpretations and tool proposals.
- Group correlated evidence; repeated/correlated indicators are not independent confirmations.
- Report supporting, opposing and missing evidence for each interpretation.
- Keep identity, visual quality, anchor, classification, per-timeframe, synthesis and tool suitability confidence components separate.
- A score is not a probability without independent calibration; numerical confluence scores remain prohibited until formally approved.
- UNKNOWN/ABSTAIN/no conclusion is a valid result and must stop dependent drawing/proposal workflows.
- Reports are reproducible and bound to exact source evidence, chart identity, timeframe set and rule/model versions.

## Dependency direction

Consumes public contracts from 09-market-data (visible observations), 10-market-structure (versioned descriptive events), 08-chart (chart identity/viewport) and 12-analysis-tools (verified metadata where relevant). Publishes analysis/synthesis contracts to 16-application, 17-presentation and 18-validation; drawing proposals remain subject to 13-drawing, 05-interaction and 14-safety ownership. No private cross-domain imports or dependency cycles.

## Normative acceptance

Governing sources: Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; Capability Acceptance Matrix PH-01. Primary specialized capabilities: CAP-INTEL-002, CAP-INTEL-003 and CAP-INTEL-004. Related contracts: CT-INTEL-002, CT-INTEL-003 and CT-INTEL-004. Exact Section 41 clause-to-file-to-test-to-evidence mapping must be maintained centrally; this README does not claim complete coverage of all 41 requirements.

## Required validation

Test aligned, partially aligned, contradictory, missing, stale and incomparable timeframes; correlation groups and duplicate indicators; alternative hypotheses; supporting/opposing/missing evidence; confidence calibration and OOD behavior; stale-analysis invalidation and supersession; abstention/no-conclusion; deterministic report reproduction; cancellation/partial completion. Use an independently labeled corpus and report false positives, false negatives, calibration and abstention separately. Real supported MT5 visual evidence is required for target claims.

## Safety

Analysis is descriptive only. No output is a trade instruction or authorization to draw. Any drawing proposal requires verified native-tool availability, ownership protection, explicit human confirmation and fresh post-action verification in the owning domains.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, pytest and OpenTelemetry Python for explicit state semantics, strict typed contracts, deterministic validation and provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
