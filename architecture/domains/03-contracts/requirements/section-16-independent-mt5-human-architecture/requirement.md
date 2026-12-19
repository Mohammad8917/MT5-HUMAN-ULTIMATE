# CTR-028 — ردیابی معماری مستقل MT5-HUMAN

**File:** `architecture/domains/03-contracts/requirements/section-16-independent-mt5-human-architecture/requirement.md`  
**Type:** Normative requirement traceability specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Requirements Traceability  
**Consumers:** تمام ۱۸ دامنه، Safety، Interaction، Terminal، Observation و Validation.  
**Normative source:** Engineering Constitution 2026, section 16; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
نگاشت §16 به مرزهای محصول، زنجیره مشاهده تا تعامل، UI-only constraints و تفکیک دامنه‌های معماری مستقل.

## 2. Explicit exclusions
اجازه به MT5 Python API، MQL5 bridge، EA/script/custom EX5 یا اجرای سفارش.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Requirements Traceability.
- Allowed consumers: تمام ۱۸ دامنه، Safety، Interaction، Terminal، Observation و Validation.
- This file is a traceability derivative; it cannot weaken or replace its normative source.

## 4. Allowed dependencies
متن §16 و ownership matrix/ADRهای مصوب.

## 5. Forbidden dependencies and behaviors
تغییر scope محصول، external market data، hidden chart data یا execution path.

## 6. Inputs and outputs
ورودی: §16 و architecture decisions. خروجی: traceability map requirement→domain→contract→test.

## 7. Traceability record schema
requirement ID، product boundary، owner domain، consumer domains، contract IDs، prohibited paths و acceptance tests.
- Every requirement must have stable ID, source version, owner, acceptance predicate and test/evidence link.
- Links must resolve to the exact approved source and commit.


**Traceability completeness finding — OPEN / BLOCKING**

The record description above is a list of intended attributes, not the required row-level, machine-reviewable traceability matrix. This specification does not yet provide a complete mapping for each in-scope requirement to its exact normative source section and version/commit, stable requirement ID, accountable owner, measurable acceptance predicate, and resolving test/evidence reference. The presence of general Constitution/PH-01 references elsewhere in this document does not satisfy that mapping.

Do not infer missing requirement IDs, source SHAs, owners, predicates, CAP relationships, test names or evidence references. Each missing mapping remains OPEN until verified against the authoritative source and supplied by the responsible owner. This document is therefore NOT READY for implementation acceptance or Level 4 evidence closure.

## 8. Error and uncertainty behavior
هر ابهام در target identity، UI evidence یا authorization => OPEN/BLOCKED/NOT PROVEN؛ هیچ fallback به API/bridge.
- Preserve OPEN, BLOCKED, NOT PROVEN, FAIL and PASS as distinct states.
- No inference from documentation presence, branch state or green CI beyond its tested scope.

## 9. Security and privacy
حریم خصوصی screenshot/log، least privilege و عدم ذخیره credential.
- Evidence and review records are access-controlled, minimized and redacted.
- No credentials or sensitive personal data in traceability artifacts.

## 10. State ownership and concurrency
lifecycle مشاهده/تعامل باید در قراردادهای مستقل و cancellation-safe تعریف شود.
- Traceability records are versioned and immutable per commit.
- Conflicting updates require owner review; no silent overwrite.

## 11. Lifecycle and compatibility
- Source section changes trigger impact analysis for all mapped requirements, contracts, tests and CAPs.
- Deprecated IDs remain resolvable through supersedes/migration records.

## 12. Requirement and CAP mapping

- Engineering Constitution §16 is the normative product boundary; related sections are referenced only where they define supporting constraints.
- Exact PH-01 CAP traceability for this requirement:
  - CAP-OBS-001 and CAP-OBS-002: verified terminal/window identity and fresh visual capture.
  - CAP-VIS-001: visual assessment/OCR provenance, calibration and abstention.
  - CAP-CHART-001 and CAP-CHART-002: chart identity, viewport and coordinate transforms.
  - CAP-INT-001 and CAP-INT-002: authorization/allowlist and post-action verification.
  - CAP-DRAW-001: system-owned drawing identity/lifecycle.
  - CAP-VAL-001: independent traceable acceptance.
- Cross-cutting gates: G-SAFE, G-IDENTITY, G-FRESHNESS, G-PROVENANCE, G-OWNERSHIP, G-AUTH, G-VERIFY, G-PRIVACY and G-TRACE.
- These links describe traceability only; none is marked PASS by the existence of this document.

## 13. Capability mapping
CAP-OBS-001, CAP-OBS-002, CAP-CHART-001, CAP-CHART-002, CAP-INT-001, CAP-INT-002, CAP-DRAW-001, CAP-VAL-001
These are traceability relationships, not acceptance results.

## 14. Required tests
architecture boundary tests، forbidden dependency scans، no API/bridge tests، target identity, authorization, freshness و post-action verification tests.

## 15. Acceptance evidence
architecture graph، forbidden-path scan، Windows/MT5 target evidence و independent validation.
Evidence must bind to source SHA, target commit, environment, test layer, expected/actual result, artifact hash and verifier.

## 16. Release gates
- Missing source mapping or test/evidence link => OPEN/NOT PROVEN.
- Mandatory CAP verdict other than PASS blocks final Level 4 acceptance.
- No average or completion percentage overrides a blocker.

## 17. Change control
- Source changes require owner review and synchronized updates.
- Normative changes require ADR and impact analysis.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 18. Benchmark comparison
مقایسه با platform adapter boundaries و secure UI automation design؛ قبولی: UI-only, human-confirmed, fail-closed architecture.
This is a traceability quality comparison, not a ranking claim. Acceptance requires complete, machine-checkable and independently reviewable mapping.

## 19. Open decisions
- Any source ambiguity or unresolved owner is explicitly OPEN and must be assigned.
- Numeric acceptance thresholds remain OPEN until representative corpus/workload and approval exist.

## 20. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
