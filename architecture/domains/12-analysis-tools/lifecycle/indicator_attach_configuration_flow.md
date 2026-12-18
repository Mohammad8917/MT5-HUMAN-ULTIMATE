# Indicator attach and configuration flow

**Specification ID:** TOOLS-LIFE-001  
**Domain owner:** 12-analysis-tools (Verified Native Tool Catalog and Suitability)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with target-build and interaction evidence.

## 1. Single responsibility

Specify the lifecycle contract for proposing, human-authorizing, attaching and configuring a verified native indicator through the UI-owned workflow.

## 2. Non-responsibilities

This domain does not own raw mouse/keyboard execution, human approval, OS focus, capture/OCR, chart geometry, drawing-object ownership ledger or persistence. It does not execute orders or provide trading advice. No MT5 Python API, MQL5 bridge, broker/external data, scripts/EAs/custom EX5 or unapproved third-party indicators.

## 3. Owner and consumers

Owner: 12-analysis-tools. Allowed consumers: 05-interaction, 06-observation, 08-chart, 13-drawing, 14-safety, 18-validation. Public immutable tool/indicator metadata and lifecycle intent contracts only. No private cross-domain imports or dependency cycles. 05-interaction owns UI execution and post-action verification; 14-safety owns authorization policy; 13-drawing owns chart-object ownership/lifecycle where applicable.

## 4. Allowed and forbidden dependencies

Allowed: verified catalog and parameter metadata owned here, chart identity/geometry from 08-chart, fresh evidence from 06-observation, approved interaction/safety contracts and shared types from 03-contracts. Forbidden: direct UI calls, direct OS/MT5 APIs, bypassing human confirmation, modifying unknown/user-owned objects, private domain imports and mutable global instance state.

## 5. Inputs and outputs

Inputs: verified target build/catalog entry, exact parameter schema, chart/indicator identity, current observed instance state, ownership evidence where applicable, human approval reference from the owning safety flow and fresh before/after evidence. Outputs: typed lifecycle intent/metadata, expected postconditions, observed state transition and verification result with provenance. Missing ownership, approval or fresh evidence yields DENIED/UNKNOWN.

## 6. Contract and invariants

Capabilities: CAP-IND-001; CAP-INT-001; CAP-INT-002; CT-TOOLS-002; CT-INT-001/003. Normative requirements: Engineering Constitution 2026 §§31, 33, 34 and 41; PH-01 Capability Acceptance Matrix; relevant interaction and drawing contracts. Analysis Tools defines metadata only; execution and verification remain in Interaction with human confirmation.

This domain may describe the intended indicator lifecycle but must not execute it. State distinctions must include at least NOT_PRESENT, PRESENT, CONFIGURED, VISIBLE, HIDDEN, REMOVAL_PENDING, UNKNOWN and FAILED where appropriate. A state is observed only through fresh UI evidence. A transition is not successful because an input event was sent. No blind retry or toggle. User-owned/UNKNOWN instances remain immutable. Every state-changing interaction requires explicit human confirmation, allowlisted action and fresh postcondition verification.

## 7. Errors and uncertainty

Represent unavailable tool, parameter mismatch, target/chart mismatch, ambiguous instance identity, unknown ownership, missing approval, stale evidence, timeout, partial completion, cancellation and failed postcondition. Preserve exact blocker and stop dependent work.

## 8. Security and privacy

Treat dialogs and OCR as untrusted. Never execute custom binaries/scripts/EAs. Redact account/personal UI data. Enforce least privilege and human confirmation. Prohibited order/account actions remain unreachable.

## 9. State, concurrency and lifecycle

Instance lifecycle state is scoped to exact chart identity, tool/indicator ID, target build and evidence generation. Serialize changes per chart/instance or prove race safety. Cancellation leaves an explicit UNKNOWN/FAILED state. Resource cleanup and shutdown are deterministic. No global mutable instance registry without explicit ownership contract.

## 10. Traceability

Engineering Constitution 2026 §§31, 33, 34, 40 and 41; PH-01 Capability Acceptance Matrix CAP-IND-001, CAP-INT-001/002, CAP-DRAW-001 and CAP-VAL-001 as applicable; related CT-TOOLS-002, CT-INT-001/003 and CT-DRAW-001; gates G-AUTH, G-OWNERSHIP, G-VERIFY, G-FRESHNESS, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Unit/contract tests for lifecycle state machine and parameter schema; authorization denial tests; ownership protection tests; target integration tests on real MT5 build; fresh pre/post capture verification; duplicate/ambiguous instance tests; timeout/cancellation/partial completion; user-owned/UNKNOWN non-removal; visibility toggle idempotency; prohibited order action unreachable; independent Validation review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record commit/build/configuration, target OS/MT5 build, chart/indicator identity, catalog/parameter version, ownership and approval references, before/after screenshot hashes, exact commands/output, expected/actual state, failure reason and independent verifier. Mocks prove state logic only; real UI target evidence is mandatory for lifecycle claims. Thresholds remain OPEN pending target protocol.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit state machines), Pydantic (typed lifecycle contracts), pytest (fault-injection/negative tests), and OpenTelemetry Python (traceable operations). This is a domain-specific quality rubric, not a global ranking claim.
