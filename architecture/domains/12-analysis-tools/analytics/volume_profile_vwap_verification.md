# Volume Profile and VWAP verification

**Specification ID:** TOOLS-AN-002  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Specify actual-build verification of native or approved equivalent Volume Profile and VWAP source, calculation, parameters and visibility.

## 2. Non-responsibilities

No drawing-object identity/ownership/lifecycle, chart geometry/coordinates, market-structure interpretation, MTF synthesis, raw screenshot/OCR implementation, mouse/keyboard execution, authorization or post-action verification. No direct MT5 Python API, MQL5 bridge, broker/external data, scripts/EAs/custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 06-observation, 09-market-data, 11-intelligence, 18-validation. Publish verified immutable, versioned catalog/metadata/suitability contracts only. No private cross-domain imports or dependency cycles. This domain does not create, edit or delete chart objects.

## 4. Allowed and forbidden dependencies

Allowed: verified terminal/build identity from 07-terminal, visual evidence/provenance from 06-observation, chart context from 08-chart, descriptive analysis requirements from 10/11 through public contracts, shared types from 03-contracts and explicit validation ports. Forbidden: direct UI execution, private internals of other domains, external catalog assumptions, mutable global inventory, and unverified binaries/data sources.

## 5. Inputs and outputs

Inputs: exact terminal executable/build/version/locale, target evidence captures, visible menu/dialog/tool identity, parameter metadata and source provenance. Outputs: immutable catalog item or availability/suitability disposition with stable ID, localized labels, build scope, evidence references, limitations, confidence/uncertainty and verification status. Unknown identity or incomplete evidence remains UNKNOWN/NOT PROVEN.

## 6. Contract and invariants

Capabilities: CAP-ANALYTICS-001; CAP-TOOLS-001; CT-ANALYTICS-001; CT-TOOLS-001. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 volume/tool requirements where applicable. No assumed native availability, fabricated volume-at-price or VWAP without verified source/formula/session anchor.

Separate availability disposition (SUPPORTED/UNSUPPORTED/DEFERRED or more granular approved labels) from acceptance verdict (PASS/FAIL/BLOCKED/OPEN/NOT PROVEN/NOT APPLICABLE/DEFERRED). Every supported claim requires actual-build evidence, observed UI identity, parameters/constraints and reproducible verification. A mock or documentation listing cannot prove installed-target availability.

## 7. Errors and uncertainty

Represent target build mismatch, incomplete inventory, ambiguous/localized label, inaccessible dialog, missing parameter source, unsupported indicator, unknown binary provenance, version drift and failed verification. Never silently substitute a similarly named tool.

## 8. Security and privacy

Treat UI text and tool metadata as untrusted. Do not execute scripts, EAs, custom binaries or third-party indicators in current scope. Redact account/personal UI data from evidence. Catalog metadata cannot grant execution authority.

## 9. State, concurrency and lifecycle

Catalog snapshots are immutable and content/version-bound to a terminal build and locale. Updates create new versions with compatibility diffs. Concurrent inventory scans are isolated per target terminal. Resource/capture lifecycles are delegated to owners; cancellation and shutdown must be deterministic.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002, CAP-IND-001, CAP-ANALYTICS-001 and CAP-VAL-001 where applicable; related CT-TOOLS-001/002, CT-ANALYTICS-001 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain a central traceability-register obligation.

## 11. Required tests

Unit/contract tests for catalog schemas and dispositions; adapter/target tests on declared real MT5 builds; inventory completeness and localization fixtures; unsupported/unverified tool denial; build upgrade/downgrade compatibility; parameter source and rendering verification; evidence hash/provenance; volume tick/real distinction and VWAP/Profile source checks as applicable; negative tests proving no unsupported tool is proposed. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, exact MT5 executable/build/locale, target OS, screenshot/dialog hashes, inventory method, tool IDs/labels/menu paths, parameter evidence, exact commands and outputs, expected/actual disposition, independent reviewer and compatibility scope. Numeric availability/accuracy thresholds remain OPEN until target inventory and measurement protocol are approved.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit version semantics), Pydantic (typed metadata), pytest (contract/regression tests), Ruff/uv (reproducible tooling where relevant) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
