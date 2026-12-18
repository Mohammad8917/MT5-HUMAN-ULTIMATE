# Section 07 security and privacy requirement

**Specification ID:** SAFE-REQ-007  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent negative and integrated evidence passes.

## 1. Single responsibility

Trace Section 07 security/privacy obligations to threat model, secrets, redaction, evidence retention and export controls.

## 2. Scope and non-responsibilities

This requirement file records the Safety-owned traceability boundary only. It does not replace or weaken the normative Engineering Constitution or acceptance matrix. It does not implement chart analysis, capture/OCR, geometry, tool catalog, drawing lifecycle, UI execution or persistence. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 02-configuration, 04-platform, 06-observation, 15-persistence, 18-validation. Public policy contracts only; no private cross-domain imports or dependency cycles. Each implementation domain retains ownership of its own adapters and enforcement points.

## 4. Allowed and forbidden dependencies

Allowed: policy contracts from 14-safety, action/evidence contracts from 05/06/07, secure configuration from 02/04, persistence/export contracts from 15 and independent verification from 18. Forbidden: direct UI/OS calls, direct MT5 APIs, private imports, hidden exceptions, permissive fallback, mutable global policy and bypass of safety gates.

## 5. Inputs and outputs

Inputs: normative requirement version, exact product phase/scope, policy and threat-model versions, action/data inventory, owning contracts, tests and evidence. Outputs: traceability record linking requirement clauses to owner, contract, enforcement point, negative tests, evidence artifact and acceptance verdict. Missing clause mapping remains OPEN; missing execution evidence remains NOT PROVEN.

## 6. Contract and invariants

Capabilities: CAP-OPS-001; CAP-DATA-001; CAP-QUAL-001; CAP-VAL-001; CT-ENG-001; CT-VAL-001. Normative source: Engineering Constitution 2026 Section 7 and related clauses; PH-01 Capability Acceptance Matrix; applicable product/security/privacy acceptance requirements. Trace Section 07 security/privacy obligations to threat model, secrets, redaction, evidence retention and export controls.

The requirement must be decomposed into individually testable assertions with exact source clause and owner. Do not invent sub-requirement IDs or claim all 41 requirements are mapped. Current-scope safety invariants are non-overridable: automated_order_execution=false and human_confirmation_required=true. Prohibited order actions and all aliases are denied. A future automated-trading phase is not enabled or authorized by this file. Acceptance requires inspectable evidence for every mandatory assertion; documentation presence is not PASS.

## 7. Errors and uncertainty

Represent ambiguous normative wording, missing owner, missing enforcement point, untested alias, configuration bypass, incomplete threat model, evidence mismatch, privacy leak and unresolved future-phase dependency. Keep OPEN/BLOCKED/NOT PROVEN distinct; do not aggregate into PASS.

## 8. Security and privacy

Apply least privilege, purpose limitation, data minimization, redaction, secret isolation and auditability. Never expose credentials/account/personal information in source, screenshots, logs or exported evidence. No external data or order action.

## 9. State, concurrency and lifecycle

Requirement/traceability records are immutable and versioned. Every evidence link binds to exact commit/build/configuration and policy version. Updates create new reviewed versions; stale evidence cannot satisfy a new clause revision. Shutdown and partial validation results remain explicit.

## 10. Traceability

Engineering Constitution 2026 §§7, 40 and 41; PH-01 Capability Acceptance Matrix CAP-OPS-001; CAP-DATA-001; CAP-QUAL-001; CAP-VAL-001; CT-ENG-001; CT-VAL-001; related CT-INT-001, CT-ENG-001 and CT-VAL-001 where applicable; gates G-SAFE, G-AUTH, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 clause mapping remains a central traceability-register obligation.

## 11. Required tests

Clause-to-test traceability; negative tests across UI/API/config/adapter/recovery/alias paths; prohibited-action denial without invoking real orders; human confirmation and expiry; secret/PII leak scans; retention/export authorization; dependency and policy bypass tests; fault injection and shutdown; independent security/Validation review. No skipped, xfailed or weakened mandatory assertions.

## 12. Acceptance evidence

Record normative source commit/version and exact clause, implementation/enforcement commit, target configuration, test command/output, negative-case results, artifact hashes, policy/threat-model version, reviewer and verdict. Mock-only evidence cannot prove integrated enforcement. Any safety bypass or privacy leak is a release blocker.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit policy semantics), Pydantic (typed requirement records), pytest (negative security tests), and OpenTelemetry Python (traceability). This is a domain-specific quality rubric, not a global ranking claim.
