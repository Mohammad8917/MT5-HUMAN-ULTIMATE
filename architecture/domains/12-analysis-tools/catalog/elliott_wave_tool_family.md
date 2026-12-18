# Elliott Wave tool family

**Specification ID:** TOOLS-CAT-007  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Define catalog metadata for verified native Elliott Wave drawing tools and their visible parameter/anchor constraints.

## 2. Non-responsibilities

No drawing-object instance ownership/lifecycle, chart geometry/coordinate transforms, market interpretation, screenshot/OCR implementation, mouse/keyboard execution, authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts, EAs, custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 08-chart, 13-drawing, 18-validation. Public immutable, versioned catalog contracts only. No private cross-domain imports or dependency cycles. This domain describes tools; it does not operate them.

## 4. Allowed and forbidden dependencies

Allowed: verified target identity/build from 07-terminal, actual UI inventory evidence from 06-observation, chart geometry constraints from 08-chart, shared contracts from 03-contracts and explicit validation ports. Forbidden: direct UI execution, private internals of other domains, external catalog assumptions, unverified binaries, mutable global inventory and network access.

## 5. Inputs and outputs

Inputs: exact MT5 executable/build/version/locale, visible tool menu/dialog evidence, native tool identity and localized labels, supported anchor types/parameters, constraints and provenance. Outputs: immutable family catalog entry with stable ID, family/subfamily, menu path, build scope, observed capabilities/limitations, parameter metadata, evidence hashes and availability/verification state. Unknown capabilities remain UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-001; CAP-TOOLS-002; CAP-TOOLS-003; CT-TOOLS-001/002/003. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 where applicable. Tool availability does not validate wave interpretation; market-structure/intelligence domains own descriptive analysis.

Family grouping is organizational metadata only. Every individual tool requires its own observed identity, version/build, parameters, constraints and verification. Do not infer native status from naming conventions or documentation. Distinguish tool capability from analytical suitability and from drawing-object ownership. No catalog entry grants action authorization.

## 7. Errors and uncertainty

Represent ambiguous label, localized menu mismatch, missing parameter evidence, target build mismatch, unverified anchor semantics, unavailable tool, duplicate catalog identity and stale inventory. Fail closed; do not substitute a similarly named tool.

## 8. Security and privacy

Treat UI text and inventory evidence as untrusted. Do not execute scripts, EAs, custom binaries or third-party indicators in current scope. Redact account/personal information. No direct chart mutation is owned here.

## 9. State, concurrency and lifecycle

Catalog entries are immutable and content/version-bound to target build/locale. Changes create new versions and compatibility records. Concurrent scans cannot merge incompatible terminal instances. Capture/process resource lifecycle remains with owning adapters; cancellation and shutdown are deterministic.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002/003, CAP-IND-001 and CAP-VAL-001 where applicable; related CT-TOOLS-001/002/003 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Catalog schema/version contract tests; real MT5 build/locale inventory; positive/negative/ambiguous label cases; build compatibility and localized menu changes; parameter/anchor capability verification; unsupported/unverified tool denial; boundary tests proving no object lifecycle or UI execution occurs in this domain; independent review. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 version/build/locale, screenshot/menu/dialog hashes, inventory method, tool-specific metadata, exact commands/output, expected/actual capability disposition, compatibility scope and independent verifier. Documentation/mocks alone cannot prove target availability. Metrics remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit version semantics), Pydantic (typed catalog records), pytest (contract/regression tests), uv (reproducible tooling) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
