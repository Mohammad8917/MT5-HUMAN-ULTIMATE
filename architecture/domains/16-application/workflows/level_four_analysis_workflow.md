# Level Four Analysis Workflow

- **Specification ID:** APP-WF-L4-001
- **Owner:** 16-application
- **Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED
- **Acceptance:** NOT PROVEN · **Release:** BLOCKED

## Single responsibility
Define application sequencing and evidence gates for the complete Level 4 descriptive chart-analysis workflow across independent visual observations, market-structure analysis, multi-timeframe synthesis and uncertainty reporting.

## Non-responsibilities
No analytical rule implementation, data acquisition outside approved MT5 visual evidence, tool selection internals, drawing execution, order execution or trading recommendation. Each capability domain owns its algorithm and acceptance semantics.

## Required inputs
Fresh provenance-linked observations for each requested timeframe; verified chart identity and viewport; versioned rulebook/configuration; capability availability dispositions; request deadline and cancellation. A timeframe without its own valid visual evidence is missing, not inferred from another timeframe.

## Orchestration sequence
Validate scope and mandatory capability availability; verify identity/freshness/provenance; request chart context and market-structure findings; request liquidity/zone/advanced-analysis components only when supported by accepted visual evidence; request independent per-timeframe findings; synthesize confluence/conflict without double-counting correlated evidence; preserve alternatives, uncertainty, invalidation and abstention; persist report and evidence lineage; return descriptive report. Candidate zones remain candidates. Conflicts cannot be averaged away.

## Level 4 gate
No overall Level 4 PASS unless every mandatory CAP in the normative advanced acceptance standard is independently PASS with reproducible evidence, target-dependent inventory/runtime checks pass, and the complete observation-to-analysis-to-proposal-to-human-authorization-to-visual-verification chain is demonstrated. OPEN, BLOCKED, DEFERRED, FAIL or NOT PROVEN cannot be converted into PASS by percentages.

## Failure and stop behavior
Stale/missing evidence, chart mismatch, missing timeframe, unsupported mandatory capability, OOD input, rulebook mismatch, contradiction beyond approved policy or persistence failure yields ABSTAIN/UNKNOWN or the normative verdict. No external data fallback and no fabricated certainty.

## Domain CAPs and contracts
CAP-INTEL-002, CAP-INTEL-003, CAP-INTEL-004, CAP-ANALYTICS-001, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. Contracts: CT-INTEL-002/003/004, CT-CHART-001/002, CT-VIS-002 and CT-DATA-001.

## Mandatory architectural invariants
- Application coordinates published contracts and never owns another domain's semantic logic or private implementation.
- No MT5 Python API, MQL5 bridge, broker/external market data, hidden tick/depth/history, order execution or trading recommendation.
- automated_order_execution=false and human_confirmation_required=true remain mandatory.
- buy/sell/close/modify/new_order/one_click and aliases are forbidden, including through future extensions.
- Unknown identity, stale evidence, uncertain ownership, denied/expired approval or unverified outcome stops dependent work.
- Explicit typed contracts, request IDs, correlation, deadlines, cancellation, bounded resources and deterministic cleanup are mandatory.
- No global mutable state; immutable request/result snapshots. No reliance on the GIL for correctness.
- Sensitive screenshots/OCR/window data are minimized, access-controlled, redacted and retained only under approved policy.

## Traceability
- **41-item requirements:** Sections 17, 24 and 27 as applicable; Section 25 for evidence/time; Section 35 for prohibitions; advanced Level 4 requirements remain normative.
- **CAPs:** as explicitly listed below; CAP-OPS-001 and CAP-VAL-001 are cross-cutting where applicable.
- **Contracts:** 03-contracts and domain-owned contracts named below. No new contract ID is invented here.

## Required verification
Architecture boundary/no-cycle tests; state and contract tests; negative and fault injection; cancellation, timeout, restart and shutdown; security/privacy redaction; real adapter integration for runtime claims.

## Acceptance evidence
Exact commit, configuration, contract/schema versions, reproducible test outputs, fault transcripts, evidence hashes and independent review. Mocks cannot prove target runtime behavior.

## Benchmark rubric
Relevant practices from Django, FastAPI, Pydantic, SQLAlchemy, pytest and OpenTelemetry Python; reference rubric only, not a ranking claim.

**Final disposition:** Specification only. Implementation and acceptance are NOT PROVEN; release remains BLOCKED.