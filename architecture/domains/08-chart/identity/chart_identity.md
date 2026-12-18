# Chart Identity

**Specification ID:** CHART-ID-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Identify one visible chart instance within a verified MT5 terminal window and distinguish it from other charts, tabs, detached windows and subwindows.

## Non-responsibilities
Does not identify the terminal process itself, select a chart through UI automation, infer market structure, or assert symbol/timeframe without evidence.

## Owner and dependencies
Owner: 08-chart. Consumers: chart snapshot, geometry, viewport, 10-market-structure, 11-intelligence and 13-drawing. Depends on 07-terminal terminal/window identity and 06-observation evidence. Forbidden: direct OS APIs, MT5 Python API, MQL5 bridge, broker APIs, drawing object ownership and market interpretation.

## Identity model
ChartIdentity contains opaque chart_instance_id, terminal_instance/generation references, window identity reference, chart-region/tab/subwindow role, observed symbol/timeframe references, layout generation, source evidence ID/hash, detection method/version, observed time and status: VERIFIED, AMBIGUOUS, PARTIAL, UNKNOWN or INVALIDATED.

Identity is evidence-based and generation-scoped. Pixel position or tab order alone is not a stable identity.

## Rules
- Distinguish main chart pane from indicator subwindows, navigator/toolbox panels, detached chart windows and non-chart dialogs.
- When multiple charts are visually plausible, return AMBIGUOUS rather than choosing the largest or active-looking region without a validated rule.
- A chart identity must bind to the current terminal generation and window identity.
- Symbol/timeframe are observed attributes of a chart identity, not its sole identity key.
- Chart rearrangement, tab changes, detachment, terminal restart or ambiguous region detection invalidates affected chart identity.
- No chart identity authorizes interaction or drawing mutation.

## Errors and uncertainty
Missing chart boundary, occlusion, multiple candidate panes, stale window identity, layout ambiguity and conflicting symbol/timeframe labels remain explicit.

## Security and lifecycle
Immutable chart identity records. No global current-chart singleton across multiple terminal instances. Sensitive account UI is not part of chart identity.

## Traceability
CAP-CHART-001 primary; CAP-CHART-002 for geometry/mapping; supporting CAP-OBS-001, CAP-OBS-002 and CAP-VIS-001. Contracts CT-CHART-001, CT-VIS-001 and CT-WIN-001. Constitution §§17.2, 24.2 and 31; Chart Analysis Traceability mapping. Exact 41-section requirement IDs to be resolved centrally.

## Tests and acceptance
Test multiple charts, tabs, detached windows, indicator subwindows, dialogs, layout changes, same symbol/timeframe on different charts, terminal restart and ambiguous panes. Real MT5 screenshots are mandatory for target claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare explicit identity modeling with Pydantic, image-region handling with Pillow, adversarial fixtures with pytest and provenance with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.