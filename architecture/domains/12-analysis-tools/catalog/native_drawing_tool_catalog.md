# Native drawing tool catalog

**Specification ID:** TOOLS-CAT-011  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Define the canonical catalog schema and completeness rules for native MT5 drawing tools.

## 2. Non-responsibilities

No drawing-object instance identity/ownership/lifecycle, chart geometry/coordinate transforms, market interpretation, screenshot/OCR implementation, mouse/keyboard execution, authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts, EAs, custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 07-terminal, 08-chart, 13-drawing, 18-validation. Public immutable, versioned catalog contracts only. No private cross-domain imports or dependency cycles. This domain publishes metadata; it does not operate tools or mutate chart objects.

## 4. Allowed and forbidden dependencies

Allowed: verified target identity/build from 07-terminal, actual UI inventory evidence from 06-observation, chart geometry constraints from 08-chart, shared contracts from 03-contracts and explicit validation ports. Forbidden: direct UI execution, private internals of other domains, external catalog assumptions, unverified binaries, mutable global inventory and network access.

## 5. Inputs and outputs

Inputs: exact MT5 executable/build/version/locale, actual menu/dialog evidence, native tool/indicator identity, localized labels, parameter definitions, anchor capabilities, constraints, rendering/visibility observations and provenance. Outputs: immutable catalog schema/version and individual catalog entries with stable IDs, family, menu path, build scope, parameters, capabilities/limitations, evidence hashes, availability disposition and verification status.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-001; CAP-TOOLS-002; CAP-TOOLS-003; CT-TOOLS-001/002/003. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 for indicator/volume semantics where applicable. No assumed complete tool count; only actual-build inventoried and evidenced entries may be marked verified.

Catalog schema must distinguish observed metadata, inferred descriptions and unknown fields. Each entry is individually traceable to target evidence and exact build. Family-level coverage does not prove individual item coverage. Tool availability, suitability, authorization and acceptance are separate. No catalog completeness percentage may hide missing mandatory entries or unsupported target environments.

## 7. Errors and uncertainty

Represent incomplete inventory, duplicate IDs, ambiguous labels, locale mismatch, build drift, missing parameter/anchor metadata, unsupported feature, stale evidence and unverified catalog entry. Unknown fields remain unknown; do not silently infer defaults.

## 8. Security and privacy

Treat UI metadata as untrusted. Do not execute custom binaries, scripts, EAs or unapproved indicators. Redact account/personal information from evidence. Catalog publication does not grant execution permission.

## 9. State, concurrency and lifecycle

Catalog snapshots are immutable and content-addressed. Every entry binds to target build/locale and schema version. Changes produce a new version plus compatibility diff; never mutate a published catalog in place. Concurrent scans are isolated by terminal instance. Resource cleanup is delegated to the owning capture/adapter domain.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002/003, CAP-IND-001 and CAP-VAL-001 as applicable; related CT-TOOLS-001/002/003 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain centrally registered.

## 11. Required tests

Schema and compatibility contract tests; real MT5 build/locale inventory; completeness and duplicate detection; parameter/anchor metadata validation; unsupported/unverified entry denial; build upgrade/downgrade comparison; localization and UI layout cases; provenance/hash integrity; tests proving no chart-object ownership or UI execution in catalog domain. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 version/build/locale, inventory procedure, screenshot/menu/dialog hashes, per-entry IDs/labels/parameters, exact commands/output, expected/actual availability, catalog schema version, compatibility scope and independent verifier. Documentation/mocks alone cannot prove target availability. Coverage thresholds remain OPEN pending a declared supported-build matrix.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit version semantics), Pydantic (typed schema evolution), pytest (contract/regression tests), uv (reproducible tooling) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
