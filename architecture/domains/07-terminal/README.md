# Terminal

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: کشف، هویت، چرخه عمر و وضعیت ترمینال MT5. ممنوع: استفاده از MT5 Python API یا MQL5 Bridge.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.


## Domain ownership and boundaries

07-terminal owns MT5 terminal discovery semantics, candidate resolution, composite terminal/process/window identity, generation identity, build metadata, visible broker/server identity observations, runtime/lifecycle classification, readiness evaluation and target binding. 04-platform owns the concrete Windows process/window/executable adapters and OS primitives. 06-observation owns screenshot capture, OCR and evidence provenance. 05-interaction owns human-authorized UI input and post-action verification. 08-chart owns chart identity and geometry.

## Non-negotiable invariants

- Terminal identity is a composite of verified process identity, main-window identity and current generation; PID, HWND, title or executable path alone is insufficient.
- Multiple eligible terminal candidates produce AMBIGUOUS. Never choose the first, newest or foreground candidate implicitly.
- Process restart, PID/HWND reuse, executable replacement or loss of continuity invalidates prior generation-bound state.
- Broker identity and trading-server identity are displayed UI observations, not authenticated facts. Connection state is separate from identity.
- Runtime availability, readiness for a declared observation, interaction authorization and broker connectivity are separate concepts.
- Unknown, stale, conflicting or incomplete identity evidence fails closed.
- This domain does not invoke MT5 Python API, MQL5 bridge, broker/network APIs, hidden market data, credentials or order-related actions.
- Discovery and resolution do not launch, terminate, log in to or modify the terminal.

## Dependency direction

Allowed: 03-contracts public contracts; 04-platform process/window/executable metadata ports; 06-observation evidence references; 15-persistence ports; 16-application orchestration. Forbidden: direct OS APIs in domain logic, private imports from other domains, UI implementation, broker APIs, MT5 Python API, MQL5 bridge, direct database access and circular dependencies. 04-platform owns native OS primitives; 07-terminal owns terminal-specific semantics.

## Traceability

Primary capability: CAP-OBS-001 (terminal/process/window identity; implementation boundary shared with 04-platform). Supporting capabilities: CAP-OBS-002, CAP-VIS-001, CAP-OPS-001, CAP-INT-001, CAP-INT-002, CAP-QUAL-001 and CAP-VAL-001. Contract references include CT-WIN-001, CT-WIN-002 and CT-ENG-001. Exact 41-section requirement IDs must be resolved in the central traceability register before implementation acceptance.

## Validation

Require adversarial tests for lookalike titles, multiple terminals, PID/HWND reuse, process restart, executable replacement, partial discovery, inaccessible process/window, stale evidence, locale/build conflict, generation mismatch and target retargeting. Mocks prove semantic logic only; Windows/MT5 target evidence is mandatory for compatibility claims.

## Benchmark rubric

Compare strict domain contracts with Pydantic, lifecycle/concurrency behavior with CPython, deterministic and adversarial tests with pytest, and trace correlation with OpenTelemetry Python. Apply practices relevant to each responsibility; this is not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. Release BLOCKED until every applicable CAP gate passes.
