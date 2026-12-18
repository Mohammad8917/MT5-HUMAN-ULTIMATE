# Symbol Navigation Flow

**Specification ID:** INT-NAV-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify the UI-only workflow for changing the active chart symbol and verifying the resulting chart identity.

## Non-responsibilities
Does not choose a symbol based on market recommendations, access external market data, place orders, or assert symbol availability without visual evidence.

## Owner / consumers
Owner: 05-interaction for UI sequence. Consumers: 07-terminal/08-chart for chart identity, 14-safety for authorization, 06-observation for evidence.

## Inputs / outputs
Inputs: requested symbol text, validated symbol format, target chart/window identity, pre-action capture, authorization and deadline. Outputs: dispatch status plus fresh observed symbol/chart identity.

## Contract
Use only the visible MT5 UI and approved navigation controls. The requested symbol must be exact and user-approved; no substitution based on fuzzy matching. After selection, capture fresh evidence and verify exact symbol identity, chart context and viewport generation before continuing.

## Errors / uncertainty
Symbol not found, ambiguous match, market watch dialog mismatch, delayed chart load, stale OCR, target switch or timeout results in UNKNOWN/FAILED. Never guess a similar symbol or continue on the previous chart while reporting success.

## Security / privacy
No credentials or account settings are entered. No order panel interaction. Requested value is validated and escaped before UI entry.

## State / concurrency
Serialize symbol changes per terminal/chart. Manual user change invalidates pending authorization and expected postcondition.

## Lifecycle
One symbol change per action envelope. Cancellation after dispatch requires fresh observation; no blind re-entry.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 31–34, 40–41. CAP-INT-001, CAP-INT-002, CAP-CHART-001, CAP-OBS-002, CAP-OPS-001.

## Tests
Exact symbol; unavailable symbol; similar-name collision; suffix/prefix symbols; locale variations; delayed loading; wrong chart changed; manual change race; focus loss; stale screenshot; timeout after possible entry.

## Acceptance
Requires actual MT5 build/locale tests and exact postcondition evidence. NOT PROVEN.

## Benchmark rubric
Compare input validation with Pydantic and interaction/fault testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
