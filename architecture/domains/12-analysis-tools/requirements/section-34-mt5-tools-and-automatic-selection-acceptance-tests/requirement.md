# Section 34 MT5 tools and automatic selection acceptance tests requirement

**Specification ID:** TOOLS-REQ-034  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build and independent evidence.

## 1. Single responsibility

Trace Section 34 selection and acceptance tests to evidence-based suitability, minimum-sufficient selection and safe abstention.

## 2. Non-responsibilities

No drawing-object instance ownership/lifecycle, chart geometry/coordinates, market interpretation, screenshot/OCR implementation, raw mouse/keyboard execution, human authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts/EAs/custom EX5 or unapproved third-party indicators. No trading recommendation or order execution.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 10-market-structure, 11-intelligence, 13-drawing, 14-safety, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 05-interaction owns UI execution; 14-safety owns approval; 13-drawing owns object instances and lifecycle.

## 4. Allowed and forbidden dependencies

Allowed: verified catalog/metadata/parameter schemas owned here; descriptive objectives/events from 10/11 through public contracts; chart constraints from 08-chart; safety/interaction contracts; shared types from 03-contracts and validation from 18-validation. Forbidden: direct UI calls, private imports, unverified catalog entries, assumed parameters, mutable global selection state and any bypass of human approval.

## 5. Inputs and outputs

Inputs: explicit analytical objective, validated source evidence, approved rule/event references, target build/locale, verified tool catalog, capability/limitation metadata, parameter schemas, chart constraints and existing-object context from owning domains. Outputs: typed suitability decision or minimum-sufficient tool proposal with rationale, alternatives, constraints, parameter validation, expected postconditions, evidence references and abstention reasons.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-002; CAP-TOOLS-003; CAP-INTEL-002; CAP-INTEL-004; CT-TOOLS-002/003. Normative requirements: Engineering Constitution 2026 §§31, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 overlay/tool-selection requirements. Tool-selection output is a proposal, never authorization. Tool availability, suitability, parameter validity, ownership, approval and acceptance are separate gates. Selection must be minimum-sufficient, evidence-backed and explain why each selected tool is necessary and why alternatives were rejected. If no verified suitable tool exists, return NO_PROPOSAL/ABSTAIN.

## 7. Errors and uncertainty

Represent invalid objective, weak/contradictory analysis, stale evidence, unavailable tool, unsupported parameter, unsuitable chart mode, duplicate/clutter risk, unknown object ownership, missing approval and unverified postcondition. Do not silently substitute a tool or parameter.

## 8. Security and privacy

Treat analysis and UI metadata as untrusted. Do not execute scripts, EAs, custom binaries or third-party indicators. Redact account/personal data. No order/account-changing action or trade recommendation. Human confirmation is mandatory for sensitive permitted visual interaction.

## 9. State, concurrency and lifecycle

Selection decisions are immutable and scoped to one analysis cycle, target build, chart identity and evidence generation. Catalog/parameter version changes invalidate dependent proposals. Concurrent selectors cannot mutate shared state. Proposals expire when source analysis or chart context becomes stale. Cancellation is explicit.

## 10. Traceability

Engineering Constitution 2026 §§31, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002/003, CAP-IND-001, CAP-INTEL-002/004 and CAP-VAL-001 where applicable; related CT-TOOLS-001/002/003, CT-INTEL-002/004 and CT-VAL-001; gates G-FRESHNESS, G-PROVENANCE, G-OWNERSHIP, G-AUTH, G-VERIFY and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/property tests for suitability and minimum-set invariants; contract tests for catalog and proposal schemas; real target-build availability tests; positive/negative/boundary objective cases; missing/contradictory evidence; unavailable/unsupported tool; invalid parameter; duplicate/clutter/ownership risk; stale analysis and chart changes; no-tool abstention; tests proving no UI call occurs before approval; human-confirmation and postcondition integration tests; independent Validation review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target MT5 build/locale, objective and source analysis IDs, evidence hashes, catalog/parameter versions, exact commands/output, selected and rejected alternatives with rationale, expected/actual suitability, abstention/error analysis and independent reviewer. Mocks prove selection logic only; target claims require real MT5 evidence. Numeric suitability thresholds remain OPEN pending corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit decision semantics), Pydantic (typed proposals), pytest (negative/property tests), and OpenTelemetry Python (decision lineage). This is a domain-specific quality rubric, not a global ranking claim.
