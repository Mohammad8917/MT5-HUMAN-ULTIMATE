# Keyboard Action Allowlist

**Specification ID:** INT-INPUT-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the closed set and validation rules for keyboard events that may be used for approved visual navigation and drawing interaction.

## Non-responsibilities
Does not authorize a key event, provide a general keyboard macro engine, interpret MT5 menus, or allow order-entry shortcuts.

## Owner / consumers
Owner: 05-interaction for action catalog and dispatch constraints; 14-safety owns deny policy; 04-platform implements OS input transport.

## Allowed / forbidden dependencies
Allowed: versioned action identifiers, typed parameters and safety decision. Forbidden: raw arbitrary key-code lists from callers; text/script injection; shell hotkeys; unbounded key sequences; undocumented MT5 shortcuts.

## Inputs / outputs
Inputs: semantic keyboard action identifier, validated parameters, target identity and authorization envelope. Outputs: one bounded key event or a finite approved sequence with dispatch status.

## Allowlist requirements
The allowlist is closed by default and versioned. It may include only keyboard interactions necessary for approved visual navigation, symbol/timeframe selection and native drawing operations after exact behavior is documented and tested on the target MT5 build. Each entry defines key/modifier sequence, expected UI precondition, target, timeout, observable postcondition and forbidden contexts.

## Explicit prohibitions
No buy/sell/close/modify/new-order/one-click action, no trade-ticket confirmation, no account/password entry, no arbitrary terminal command, no script/EA execution, no shell/OS command, and no sequence that could trigger an order action. A key sequence with ambiguous context is denied.

## Errors / uncertainty
Unknown action ID, undocumented shortcut, changed MT5 build, unexpected modal dialog, focus mismatch or uncertain key delivery blocks execution.

## Security / privacy
Validate key sequence against a fixed catalog; reject caller-supplied arbitrary scan codes. Avoid capturing or logging sensitive typed values. Never type credentials.

## State / concurrency
Serialize key events; modifier state must be reset safely. Sequence cannot be interleaved with mouse or other keyboard action.

## Lifecycle
Each allowlisted action is a single-use bounded command; key-down and key-up state is cleaned up on all possible paths. Uncertain delivery requires fresh capture, not replay.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-INT-001 and CAP-INT-002; related CAP-OPS-001.

## Tests
Positive each approved key; exhaustive negative unknown key/action; all order hotkeys denied; modal dialog; wrong focus; modifier stuck; cancellation; timeout after possible delivery; target build/version mismatch; sequence interleaving denied.

## Acceptance
Requires approved per-build catalog and independent safety tests. NOT PROVEN until every entry has actual MT5 evidence.

## Benchmark rubric
Compare schema validation with Pydantic and adversarial tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
