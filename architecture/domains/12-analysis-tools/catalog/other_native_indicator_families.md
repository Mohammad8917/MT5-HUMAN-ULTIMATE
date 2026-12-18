# Other native indicator families

**Specification ID:** TOOLS-CAT-014  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Define controlled classification and evidence requirements for native indicator families not covered by dedicated family specifications.

## 2. Non-responsibilities

No drawing-object instance ownership/lifecycle, chart geometry/coordinate transforms, market interpretation, screenshot/OCR implementation, mouse/keyboard execution, authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts, EAs, custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 07-terminal, 08-chart, 11-intelligence, 18-validation. Public immutable, versioned catalog contracts only. No private cross-domain imports or dependency cycles. This domain publishes metadata and constraints, not chart modifications.

## 4. Allowed and forbidden dependencies

Allowed: verified target identity/build from 07-terminal, actual UI inventory evidence from 06-observation, chart geometry constraints from 08-chart, shared contracts from 03-contracts and explicit validation ports. Forbidden: direct UI execution, private internals of other domains, external catalog assumptions, unverified binaries, mutable global inventory and network access.

## 5. Inputs and outputs

Inputs: exact MT5 executable/build/version/locale, visible tool/indicator menu and parameter dialog evidence, stable identity, localized labels, input parameters, rendering/scale/anchor constraints and provenance. Outputs: immutable family catalog entry with stable ID, family/subfamily, build scope, observed capabilities/limitations, parameters, evidence hashes, availability disposition and verification state. Unknown capabilities remain UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-001; CAP-TOOLS-002; CAP-IND-001; CT-TOOLS-001/002. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 where applicable. Unknown families remain unclassified until reviewed; this category must not become a catch-all for unsupported indicators.

Family grouping is not proof of completeness or availability. Each individual indicator/tool must have exact target evidence and a separately verified parameter schema. Distinguish tool identity, availability, suitability, analytical validity, authorization and acceptance. No assumed defaults or inferred native status.

## 7. Errors and uncertainty

Represent ambiguous label, locale mismatch, missing parameter source, build drift, unsupported indicator, unknown scale behavior, duplicate catalog identity and stale evidence. Unknown metadata stays unknown; never substitute a similarly named entry.

## 8. Security and privacy

Treat UI content as untrusted. Do not execute scripts, EAs, custom binaries or third-party indicators in current scope. Redact account/personal UI data. Metadata cannot grant permission to act.

## 9. State, concurrency and lifecycle

Catalog entries are immutable and content/version-bound to exact target build/locale. Changes create a new version with compatibility delta. Concurrent scans are isolated by terminal instance. Capture/resource lifecycle belongs to the owning adapter; cancellation and shutdown are deterministic.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002, CAP-IND-001 and CAP-VAL-001 where applicable; related CT-TOOLS-001/002 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Catalog schema/version contract tests; real MT5 build/locale inventory; parameter and visible rendering verification; unsupported/unverified tool denial; build compatibility; locale/theme/DPI variations; stale inventory; family classification and unknown family tests; boundary tests proving no object lifecycle or UI execution occurs in this domain; independent review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 version/build/locale, screenshot/menu/dialog hashes, inventory procedure, tool/indicator identity and parameter evidence, exact commands/output, expected/actual availability and independent reviewer. Documentation/mocks alone cannot prove target availability. Metrics remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit version semantics), Pydantic (typed metadata), pytest (contract/regression tests), uv (reproducible tooling) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
