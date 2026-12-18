# Section 32 visible market state detection and tool selection requirement

**Specification ID:** INT-REQ-032  
**Domain owner:** 11-intelligence (Cross-Timeframe Synthesis and Abstention)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Level 4 release remains BLOCKED until all mandatory specialized CAPs pass independently.

## 1. Single responsibility

Trace Section 32 requirements to Intelligence-owned descriptive state and tool-selection inputs without taking over Analysis Tools ownership.

## 2. Scope and non-responsibilities

This file covers only Intelligence-owned requirements and contract boundaries. It does not own chart capture/OCR, chart geometry, raw data extraction, market-structure rule definitions, native-tool inventory, drawing-object lifecycle, UI execution, authorization or persistence. It does not recommend trades or perform order/account actions. No MT5 Python API, MQL5 bridge, broker/external feed or hidden market data.

## 3. Owner and allowed consumers

Owner: 11-intelligence. Allowed consumers: 10-market-structure, 12-analysis-tools, 18-validation. Public immutable versioned contracts only. No private cross-domain imports or dependency cycles. For requirement files, ownership describes the Intelligence traceability responsibility, not exclusive ownership of all cross-domain work.

## 4. Allowed and forbidden dependencies

Allowed: versioned events from 10-market-structure, visible evidence/provenance from 09-market-data, chart identity/viewport from 08-chart, verified tool metadata from 12-analysis-tools, shared contracts from 03-contracts and independent verdicts from 18-validation. Forbidden: direct UI/OS calls, MT5/broker/network APIs, unverified catalog assumptions, direct database access, mutable global analysis state and private imports.

## 5. Inputs and outputs

Inputs: independently validated timeframe evidence, chart/symbol identity, visible viewport generation, freshness/provenance, descriptive structure events, tool metadata where relevant, explicit rule versions and uncertainty. Outputs: immutable descriptive analysis/report/requirement trace with per-timeframe results, alignment/conflict/missing evidence, alternatives, confidence components, abstention and source lineage. Unknown prerequisites remain UNKNOWN/BLOCKED.

## 6. Contract and invariants

Capabilities: CAP-INTEL-002; CAP-TOOLS-001; CAP-TOOLS-002; CT-INTEL-002; CT-TOOLS-001/002. Normative sources: Engineering Constitution 2026 §§32, 40 and 41; Advanced Market Structure and Multi-Timeframe Acceptance PH-01; PH-01 Capability Acceptance Matrix. Tool selection consumes accepted state and verified catalog metadata; it cannot bypass safety, availability or human confirmation.

For Section 32/41 requirement files, every normative assertion must be mapped to an owner, contract, test and evidence artifact in the central traceability register. Do not invent sub-requirement IDs or claim all obligations are covered by this file. Level 4 is a conjunctive gate: all mandatory CAPs must be PASS with independent evidence. No percentage or summary score can compensate for an unmet mandatory capability.

## 7. Errors and uncertainty

Represent missing/stale timeframe, symbol/chart mismatch, incomplete viewport, unsupported tool, rule-version mismatch, unresolved conflict, uncalibrated confidence, absent provenance and no-conclusion outcome. A report must preserve blocker reasons and cannot silently omit failed dimensions.

## 8. Security and privacy

Use only approved evidence; minimize retained screenshots and redact account/personal information. No report text authorizes a UI action or trading activity. No buy/sell or position management recommendation.

## 9. State, concurrency and lifecycle

Reports and analysis snapshots are immutable and content/version-bound. A report must identify exact source cycle and upstream versions. Concurrent timeframe tasks cannot mix symbol, chart, frame or rule versions. Supersede stale reports after evidence changes; cancellation and shutdown are deterministic.

## 10. Traceability

Engineering Constitution 2026 §§32, 40 and 41; PH-01 Capability Acceptance Matrix CAP-INTEL-002/003/004, CAP-TOOLS-003 and CAP-ANALYTICS-001 where applicable; related CT-INTEL-002/003/004 and G-FRESHNESS, G-PROVENANCE, G-TRACE, G-VERIFY and independent validation gates. Exact Section 41 clause mapping remains a central-register obligation and is not asserted complete by this file.

## 11. Required tests

Unit/property tests for synthesis/report invariants; contract tests for CT-INTEL-002/003/004; integration tests with real supported MT5 captures per timeframe; aligned/conflicting/missing/stale/incomparable timeframe fixtures; tool availability/ownership tests where relevant; no-conclusion and abstention tests; provenance round-trip; report reproducibility; independent Validation review. No skipped, xfailed or weakened mandatory tests.

## 12. Acceptance evidence

Record commit/build/configuration, chart identity, symbol/timeframe set, source frame hashes, upstream rule/catalog versions, corpus and labeler provenance, exact commands/output, expected/actual results, blocker/abstention analysis and independent reviewer. Mock-only evidence cannot prove target runtime or full Level 4. Numeric thresholds remain OPEN pending approved corpus and methodology.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state semantics), Pydantic (typed report/contracts), pytest (reproducible tests), and OpenTelemetry Python (lineage). This is a domain-specific quality rubric, not a global ranking claim.
