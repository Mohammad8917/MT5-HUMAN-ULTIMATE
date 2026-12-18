# Target build inventory

**Specification ID:** TOOLS-AV-003  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Define the reproducible inventory record for the exact installed MT5 target and its visible native tools/indicators.

## 2. Non-responsibilities

No drawing-object instance identity/ownership/lifecycle, chart geometry/coordinates, market interpretation, screenshot/OCR implementation, mouse/keyboard execution, authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts, EAs, custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 06-observation, 07-terminal, 11-intelligence, 18-validation. Public immutable, versioned catalog contracts only. No private cross-domain imports or dependency cycles. The catalog does not create, modify or delete chart objects.

## 4. Allowed and forbidden dependencies

Allowed: verified target identity/build from 07-terminal, visual inventory evidence from 06-observation, chart constraints from 08-chart, shared contracts from 03-contracts and explicit validation ports. Forbidden: direct UI execution, private internals of other domains, external catalog assumptions, unverified binaries, mutable global inventory and network access.

## 5. Inputs and outputs

Inputs: exact terminal build/version/locale, visible native menu/dialog evidence, tool identity and localized labels, supported parameters/constraints, capability observations and provenance. Outputs: immutable catalog item or availability disposition with stable identifier, family, menu path, build scope, capabilities/limitations, evidence hashes, confidence/uncertainty and verification state. Ambiguous or absent evidence remains UNKNOWN/NOT PROVEN.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-001; CAP-IND-001; CAP-ANALYTICS-001; CT-TOOLS-001. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 where applicable. Inventory must identify exact target build/locale and evidence; unknown or inaccessible entries remain unverified.

Catalog metadata must distinguish observed facts from inferred descriptions. Every claim is scoped to exact terminal build and locale. Availability, suitability, authorization and formal acceptance are separate decisions. Only verified native tool capabilities may be passed to downstream suitability selection. Unknown parameters and constraints are not executable assumptions.

## 7. Errors and uncertainty

Represent missing inventory evidence, localized-label ambiguity, build mismatch, inaccessible menu, unknown parameter, unsupported family, duplicate catalog identity and verification failure. Never silently map a tool to a similar label or family.

## 8. Security and privacy

UI evidence is untrusted. Do not execute scripts, EAs, custom binaries or third-party indicators in current scope. Redact account/personal information from evidence. Catalog entries do not grant permission to invoke UI actions.

## 9. State, concurrency and lifecycle

Catalog snapshots are immutable and content-addressed. Changes create new versions with compatibility diffs. Inventory scans are scoped to a terminal instance/build. Concurrent scans cannot merge incompatible builds/locales. Resource lifecycle is owned by adapters; cancellation and shutdown are deterministic.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002/003, CAP-IND-001 and CAP-VAL-001 where applicable; related CT-TOOLS-001/002/003 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Contract tests for catalog schema/version; real target inventory tests on declared MT5 builds/locales; positive/negative/ambiguous labels; absent/unavailable tool; build upgrade and compatibility diff; evidence hash/provenance checks; no custom/unapproved executable; drawing boundary tests proving catalog does not own object instances; negative tests proving unsupported tools cannot be selected. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 executable/version/build/locale, screenshot/menu/dialog hashes, inventory procedure, catalog version, exact commands/output, expected/actual availability, compatibility scope and independent reviewer. Documentation or mocks alone cannot prove target availability. Performance/coverage thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit version semantics), Pydantic (typed catalog metadata), pytest (contract/regression tests), uv (reproducible environment) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
