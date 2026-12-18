# Terminal Discovery

**Specification ID:** TERM-DISC-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Specify bounded discovery of candidate MetaTrader 5 terminal installations and currently running terminal processes/windows using approved platform ports.

## Non-responsibilities
Does not resolve which candidate the user intends, launch or install MT5, authenticate broker sessions, read account data, inspect hidden market data or perform UI interactions.

## Ownership and dependency direction
Owner: 07-terminal owns discovery semantics and candidate records. 04-platform owns Windows process, executable and window enumeration adapters. Consumers: terminal candidate resolution, startup/lifecycle orchestration and 16-application. Allowed dependency: 03-contracts and 04-platform public ports. Forbidden: direct Win32/CIM/subprocess calls inside this domain, registry or filesystem crawling outside approved adapter policy, MT5 Python API, MQL5 bridge, broker APIs and UI automation.

## Discovery scope
Discovery may examine only explicitly approved sources: configured executable path, known installation locations supplied by policy, and running processes/windows returned by the platform adapter. Every source has a declared scope and permission. No unbounded full-disk scan.

Candidate record fields: candidate_id, source_kind, normalized executable path, executable identity/hash/signature metadata when available, process ID and process-start identity when running, window handle and window-generation metadata when available, product/version metadata, observed title as untrusted display text, discovery timestamp, adapter version, evidence references and uncertainty.

## Output and ordering
Return a bounded immutable candidate collection with a discovery_run_id, policy version, completion status, per-source outcomes and omissions. Candidate ordering is deterministic. A partial discovery result must be marked PARTIAL and must not be presented as exhaustive. Empty result is distinct from discovery failure.

## Errors and uncertainty
Distinguish source unavailable, permission denied, timeout, malformed adapter record, candidate limit reached, unsupported executable and partial enumeration. Do not interpret enumeration failure as no installed terminal.

## Security and privacy
Enforce allowed roots and maximum candidate count. Treat paths, titles and executable metadata as untrusted input. Avoid logging full user paths unless required and protected. Never read credentials or account files. Discovery has no launch or execution side effect.

## State, concurrency and lifecycle
Each discovery run is isolated and immutable after completion. Cancellation and timeout are explicit; adapter resources are released. Concurrent runs cannot overwrite one another's result.

## Traceability
CAP-OBS-001 (identity/discovery prerequisite; shared with 04-platform), CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001. Contracts: CT-WIN-001 and CT-ENG-001. Normative links: Engineering Constitution 2026 §§2–4, 6–10, 17, 22–24, 27–30, 40–41; PH-01 Capability Acceptance Matrix §4, CAP-OBS-001. Exact 41-section IDs must be resolved in the central register.

## Required tests
Configured path valid/invalid; known roots; no unrestricted scan; multiple installs; running/non-running candidates; permission denial; timeout/cancellation; malformed adapter output; path normalization; symbolic link/reparse point policy; candidate cap; deterministic order; partial enumeration. Windows integration evidence is mandatory for process/executable enumeration claims.

## Acceptance
Prove bounded search, correct provenance, truthful partial/failure statuses and no unintended launch/network/API access. Acceptance NOT PROVEN.

## Benchmark rubric
Compare bounded resource behavior with CPython, path/data validation with Pydantic and pytest, and run correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.