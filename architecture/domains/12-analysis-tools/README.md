# Analysis Tools Domain (12-analysis-tools)

**Domain ID:** DOM-12-ANALYSIS-TOOLS  
**Owner:** Verified Native Tool Catalog and Suitability  
**Status:** Architecture specification only — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release remains BLOCKED until all applicable mandatory CAPs pass with exact target-build evidence.

## Single responsibility

Own the actual-build inventory and versioned catalog of native MT5 drawing/analysis tools and indicators; typed tool/indicator metadata; parameter definitions/dependencies/constraints; availability dispositions; suitability rules; and minimum-sufficient tool selection. Publish verified metadata and proposal contracts only.

## Included responsibility groups

- **Actual-build availability:** exact terminal build/locale inventory, native tool/indicator availability, compatibility and unsupported/unverified disposition.
- **Catalog:** native drawing and indicator catalogs, stable IDs, family classification, localized UI labels, menu paths, version/build provenance and compatibility deltas.
- **Metadata:** indicator inputs/source semantics, tool capabilities, limitations, anchors, style/visibility metadata and typed schema.
- **Parameters:** versioned schemas, defaults/ranges/units only when evidenced, dependency constraints and validation.
- **Suitability/selection:** objective-to-capability fit, limitations, minimum-sufficient selection, alternatives and abstention.
- **Lifecycle contracts:** attach/configure/visibility/removal intent and expected postconditions; execution and verification remain owned by Interaction.
- **Analytics capability disposition:** tick versus real volume, Volume Profile and VWAP source/formula/session/anchor verification.

## Explicit non-responsibilities

- Drawing-object identity, ownership ledger, anchors, style lifecycle, overlay creation/edit/removal and user-object protection belong to 13-drawing.
- Chart identity, viewport, scale and coordinate transforms belong to 08-chart.
- Market-structure interpretation and MTF/confluence semantics belong to 10-market-structure and 11-intelligence.
- Mouse/keyboard execution, authorization and post-action verification belong to 05-interaction and 14-safety.
- Screenshot/OCR and evidence capture belong to 06-observation.
- No direct MT5 Python API, MQL5 bridge, broker/external market data, scripts, EAs, custom EX5 or unapproved third-party indicators in current scope.

## Dependency rule

This domain consumes verified terminal identity/build, actual UI evidence, chart constraints and accepted descriptive objectives through approved public contracts. It publishes verified catalog, parameter and suitability contracts. It must not import another domain's internal implementation or create circular dependencies. It does not directly create, modify or delete chart objects. Tool selection is a proposal, never authorization.

## Availability, suitability and acceptance are separate

- **Availability disposition** describes whether an item is observed/supported on a specific target build (e.g. SUPPORTED, UNSUPPORTED, DEFERRED or an approved finer state).
- **Suitability** describes whether a verified tool is the minimum sufficient match for a validated descriptive objective and current chart constraints.
- **Authorization** is owned by the safety/interaction workflow and requires human confirmation where mandated.
- **Acceptance verdict** uses the normative PASS/FAIL/BLOCKED/OPEN/NOT PROVEN/NOT APPLICABLE/DEFERRED vocabulary. Availability or suitability never implies PASS.

No tool is considered supported without actual-build evidence. No unverified tool may be proposed. No tool may be selected solely because it exists; all-available-tools selection is prohibited.

## Volume and auction-context boundary

The actual target build must be inspected. Tick volume and real traded volume must remain distinct. Volume Profile/volume-at-price and VWAP require verified source, calculation semantics, parameters, session/anchor definition, chart visibility and target-build evidence. Do not infer volume-at-price from ordinary OHLC candles or label an unverified custom indicator as native. Missing evidence is NOT PROVEN; unavailable mandatory capability is BLOCKED unless the approved specification explicitly permits a different disposition.

## Normative traceability

Primary acceptance links: CAP-TOOLS-001, CAP-TOOLS-002, CAP-IND-001 and CAP-ANALYTICS-001; cross-domain overlay work includes CAP-TOOLS-003. Governing sources: Engineering Constitution 2026 §§31, 34, 40 and 41; PH-01 Capability Acceptance Matrix; Advanced Market Structure and Multi-Timeframe Acceptance PH-01. Related contracts include CT-TOOLS-001/002/003 and CT-ANALYTICS-001. Exact Section 41 clause-to-file-to-test-to-evidence mapping remains a central traceability-register obligation.

## Required verification

Actual-build inventory on each declared supported MT5 build/locale; schema/contract tests; parameter source and dependency validation; unsupported/unverified tool denial; build compatibility diffs; minimum-sufficient selection and no-tool abstention; indicator lifecycle state/ownership/approval/postcondition tests; tick/real volume distinction; Volume Profile/VWAP source and formula verification; independent Validation evidence. Mock-only evidence cannot establish target availability or UI lifecycle behavior.

## Benchmark rubric

Use relevant practices from CPython, Pydantic, pytest, Ruff, uv and OpenTelemetry Python for explicit version semantics, typed metadata, deterministic contract tests, reproducible tooling and provenance. This is a domain-specific quality rubric, not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
