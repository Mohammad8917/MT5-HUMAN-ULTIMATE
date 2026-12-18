# Untrusted visual input threats

**Specification ID:** SAFE-THREAT-002  
**Domain owner:** 14-safety (Safety Policy and Authorization)  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Safety release gate remains BLOCKED until independent security, negative and integrated evidence passes.

## 1. Single responsibility

Define threats arising from malicious, misleading, stale or malformed screenshot/OCR/UI content and derived observations.

## 2. Non-responsibilities

No chart analysis, market-data acquisition, screenshot/OCR implementation, chart geometry, native tool catalog, drawing-object lifecycle, raw UI execution or persistence implementation. This domain defines/enforces safety policy only. No MT5 Python API, MQL5 bridge, broker/external data, order execution or trading recommendation.

## 3. Owner and consumers

Owner: 14-safety. Allowed consumers: 06-observation, 08-chart, 09-market-data, 10-market-structure, 11-intelligence, 18-validation. Public threat/policy contracts only; no private cross-domain imports or dependency cycles. Each domain owns remediation of its components; 14-safety owns threat governance and residual-risk review.

## 4. Allowed and forbidden dependencies

Allowed: architecture and data-flow inventory from all owning domains, explicit action/evidence/secret contracts from 03-contracts and immutable audit ports. Forbidden: assumptions that UI/OCR is trusted, undocumented trust boundaries, direct UI/OS calls, direct MT5 APIs, private imports and unreviewed risk acceptance.

## 5. Inputs and outputs

Inputs: system context/data-flow diagrams, assets, trust boundaries, entry points, action/approval flows, data classification, dependency inventory, attacker capabilities and target environment. Outputs: versioned threat register with threat ID, asset, actor, preconditions, attack path, impact, likelihood rationale, preventive/detective controls, test/evidence reference, residual risk, owner and disposition.

## 6. Contract and invariants

Capabilities: CAP-VIS-001; CAP-OBS-002; CAP-INTEL-002; CAP-VAL-001; CT-VIS-001/002; CT-VAL-001. Normative sources: Engineering Constitution 2026 §§7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix; approved security/privacy requirements. Define threats arising from malicious, misleading, stale or malformed screenshot/OCR/UI content and derived observations.

Threat analysis must include at least wrong-window/process identity, stale/reused window handle, focus theft, spoofed UI, malicious OCR/chart text, screenshot prompt/instruction injection, corrupt/decompression-bomb images, coordinate/geometry manipulation, approval replay/expiry, action aliasing, prohibited order reachability, user/unknown drawing mutation, secret/PII leakage, log/export exfiltration, dependency/supply-chain compromise, process/command injection, path traversal, race conditions and resource exhaustion. Controls require testable assertions. Residual risk cannot override non-negotiable safety invariants. No automated order execution; human confirmation remains mandatory.

## 7. Errors and uncertainty

Represent unknown asset, incomplete data flow, unmodeled entry point, missing control, untested exploit path, ambiguous residual risk, target configuration drift and missing evidence. Unresolved high/critical risk blocks the affected release scope; never label unassessed risk as accepted.

## 8. Security and privacy

Apply least privilege, secure defaults, input validation, evidence provenance, secret isolation, privacy minimization and auditable approval. Threat evidence itself must be sanitized. No external market data or order execution path is permitted in current scope.

## 9. State, concurrency and lifecycle

Threat models and registers are immutable/versioned. Every assessment binds to architecture commit, target configuration and dependency versions. Changes to entry points, policy, data flows, tools or runtime trigger reassessment. Risk acceptance requires named authority, scope, rationale, compensating controls and expiry; safety invariants are not waivable.

## 10. Traceability

Engineering Constitution 2026 §§7, 35, 36, 40 and 41; PH-01 Capability Acceptance Matrix CAP-VIS-001; CAP-OBS-002; CAP-INTEL-002; CAP-VAL-001; CT-VIS-001/002; CT-VAL-001; related CT-ENG-001, CT-VAL-001 and all relevant safety/action/data contracts; gates G-SAFE, G-IDENTITY, G-AUTH, G-OWNERSHIP, G-PRIVACY, G-LIFECYCLE and G-TRACE. Exact Section 41 links remain centrally registered.

## 11. Required tests

Threat-model completeness review; abuse-case and attack-tree tests; negative tests for each identified bypass; integration tests across UI/config/adapter/recovery/alias paths; secret/PII leak scans; wrong-target and stale-identity tests; malicious OCR/visual content fixtures; approval replay/expiry; user-object protection; supply-chain and dependency scans; race/resource exhaustion tests; independent security review. No skipped, xfailed or weakened tests.

## 12. Acceptance evidence

Record architecture commit, target OS/MT5 build, threat model version, assets/trust boundaries, attack paths, control/test mapping, exact commands/output, residual risk decisions, evidence hashes and independent reviewer. A written threat model without executed tests is not proof of control effectiveness. Any prohibited-action path or unmitigated critical threat blocks release.

## 13. Benchmark rubric

Review relevant practices from CPython (explicit boundary semantics), Pydantic (strict input models), pytest (adversarial tests), and OpenTelemetry Python (audit/provenance). This is a domain-specific quality rubric, not a global ranking claim.
