# Indicator metadata

**Specification ID:** TOOLS-META-002  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build evidence.

## 1. Single responsibility

Define the canonical typed metadata model for verified native indicator identity, inputs, outputs, limitations and rendering.

## 2. Non-responsibilities

No drawing-object instance ownership/lifecycle, chart geometry ownership, market interpretation, screenshot/OCR implementation, UI execution, authorization or post-action verification. No MT5 Python API, MQL5 bridge, broker/external data, scripts/EAs/custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 07-terminal, 08-chart, 11-intelligence, 18-validation. Public immutable, versioned metadata contracts only. No private cross-domain imports or dependency cycles. This domain defines capability metadata, not execution behavior.

## 4. Allowed and forbidden dependencies

Allowed: verified target/build identity from 07-terminal, actual UI evidence from 06-observation, chart geometry constraints from 08-chart, shared typed contracts from 03-contracts and explicit validation ports. Forbidden: direct UI/OS calls, private internals of other domains, unverified vendor assumptions, mutable global metadata and network access.

## 5. Inputs and outputs

Inputs: exact target build/version/locale, observed native tool/indicator identity, visible menu/dialog evidence, parameter labels/values/types, source/units/dependencies and rendering/anchor constraints. Outputs: immutable typed metadata with stable ID, schema version, build scope, parameter definitions, capability/limitation flags, evidence references, uncertainty and verification status. Unknown fields remain UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-TOOLS-001; CAP-TOOLS-002; CAP-IND-001; CT-TOOLS-001/002. Normative requirements: Engineering Constitution 2026 §§31 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure PH-01 where applicable. No indicator metadata is considered verified without actual-build evidence and schema/version provenance.

Metadata must distinguish observed, normalized and inferred values. Every field carries source evidence or an explicit unknown reason. Parameter types, units, defaults, ranges, choices and dependencies are not assumed. Catalog availability, suitability, authorization and acceptance remain separate decisions. No metadata record grants permission to interact with MT5.

## 7. Errors and uncertainty

Represent ambiguous label, locale mismatch, missing source, unsupported type, invalid range, unknown unit, build mismatch, incomplete dependencies, schema incompatibility and stale evidence. Do not silently coerce invalid or unknown values.

## 8. Security and privacy

Treat UI metadata as untrusted. Do not execute custom binaries/scripts/EAs. Redact account/personal information from evidence. Metadata must not contain credentials or private account data.

## 9. State, concurrency and lifecycle

Metadata records are immutable and content/version-bound to target build/locale. Changes create new versions and compatibility records. Concurrent inventory scans cannot merge incompatible target builds. No mutable global metadata cache; lifecycle of source evidence remains with owning domains.

## 10. Traceability

Engineering Constitution 2026 §§31, 40 and 41; PH-01 Capability Acceptance Matrix CAP-TOOLS-001/002, CAP-IND-001 and CAP-VAL-001 as applicable; related CT-TOOLS-001/002 and CT-VAL-001; gates G-IDENTITY, G-PROVENANCE, G-TRACE and independent validation. Exact Section 41 links remain centrally registered.

## 11. Required tests

Typed schema and serialization contract tests; parameter source/provenance checks; target-build/locale inventory; unknown/missing metadata handling; incompatible build/schema tests; invalid range/type/unit tests; negative tests proving no assumed defaults and no UI execution; independent target verification. No skipped or weakened assertions.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 version/build/locale, evidence hashes and regions, metadata schema/version, per-field source references, exact commands/output, expected/actual fields and independent reviewer. Documentation/mocks alone cannot prove target metadata. Numeric thresholds remain OPEN pending target corpus and protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit type semantics), Pydantic (strict typed models), pytest (schema/contract tests), uv (reproducible tooling) and OpenTelemetry Python (provenance). This is a domain-specific quality rubric, not a global ranking claim.
