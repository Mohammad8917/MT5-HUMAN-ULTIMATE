# Tool suitability decision rules

**Specification ID:** TOOLS-SEL-002  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build and independent evidence.

## 1. Single responsibility

Define deterministic suitability checks and rejection reasons for matching verified native tools to a validated descriptive objective.

## 2. Non-responsibilities

No drawing-object instance ownership/lifecycle, chart geometry/coordinate transforms, market interpretation, screenshot/OCR implementation, raw mouse/keyboard execution, human authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts/EAs/custom EX5 or unapproved third-party indicators. No trading recommendation or order execution.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 10-market-structure, 11-intelligence, 13-drawing, 14-safety, 18-validation. Public immutable, versioned contracts only. No private cross-domain imports or dependency cycles. 05-interaction owns UI execution; 14-safety owns authorization; 13-drawing owns object instances and lifecycle.

## 4. Allowed and forbidden dependencies

Allowed: verified catalog/metadata/parameter schemas owned here; validated descriptive objective from 10/11 through public contracts; chart constraints from 08-chart; fresh evidence from 06/09; shared contracts from 03-contracts and independent verdicts from 18-validation. Forbidden: direct UI calls, private imports, unverified catalog entries, assumed parameters, mutable global decision state and any bypass of human approval.

## 5. Inputs and outputs

Inputs: explicit analytical objective and source evidence, accepted descriptive analysis, exact target build/locale, verified tool catalog, capability/limitation metadata, parameter schemas, chart mode/scale/geometry constraints, existing-object context and safety restrictions. Outputs: immutable suitability result/proposal with selected tool IDs, rationale, capability match, limitations, parameter constraints, alternatives, risk/uncertainty, expected postconditions and abstention reasons.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-002; CAP-TOOLS-003; CAP-INTEL-002; CAP-INTEL-004; CT-TOOLS-002/003. Normative requirements: Engineering Constitution 2026 §§31, 34 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 tool-selection and overlay requirements. Tool suitability is not tool availability, authorization, execution or acceptance. Every proposed tool must be verified on the exact target build and directly support a stated analytical purpose. Selection must be minimum-sufficient and explain why each tool is necessary and why alternatives are rejected. No universal indicator set or draw-everything behavior. No suitable verified tool or inadequate/conflicting evidence produces NO_PROPOSAL/ABSTAIN.

## 7. Errors and uncertainty

Represent unavailable/unsupported tool, incomplete catalog, invalid parameter, unsupported chart mode, stale source analysis, low evidence quality, duplicate/clutter risk, unknown object ownership, missing approval and unverified postcondition. Preserve exact reasons; no silent substitute.

## 8. Security and privacy

Treat catalog and analysis inputs as untrusted. Do not execute scripts, EAs, custom binaries or unapproved indicators. Redact account/personal data. No order/account-changing action or trade recommendation. Human confirmation remains mandatory for sensitive permitted visual interactions.

## 9. State, concurrency and lifecycle

Suitability results are immutable and scoped to analysis cycle, chart identity, target build, catalog/parameter version and evidence generation. Any relevant source change invalidates the proposal. Concurrent decisions cannot share mutable state. Proposal expiry and cancellation are explicit.

## 10. Traceability

Engineering Constitution 2026 §§31, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002/003, CAP-INTEL-002/004 and CAP-VAL-001 as applicable; related CT-TOOLS-001/002/003, CT-INTEL-002/004 and CT-VAL-001; gates G-FRESHNESS, G-PROVENANCE, G-OWNERSHIP, G-AUTH, G-VERIFY and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/property tests for suitability and minimum-sufficient invariants; contract tests for catalog and proposal schemas; real target-build availability tests; positive/negative/boundary objective cases; missing/contradictory/stale evidence; unsupported tool and invalid parameter; duplicate/clutter/ownership protection; no-tool abstention; tests proving no UI call before approval; human-confirmation and postcondition integration tests; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target MT5 build/locale, objective and source analysis IDs, evidence hashes, catalog/parameter versions, exact commands/output, selected/rejected alternatives and rationale, expected/actual suitability, abstention/error analysis and independent reviewer. Mocks prove suitability logic only; target claims require real MT5 evidence. Numeric thresholds remain OPEN pending corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit decision semantics), Pydantic (typed suitability records), pytest (negative/property tests), and OpenTelemetry Python (decision lineage). This is a domain-specific quality rubric, not a global ranking claim.
