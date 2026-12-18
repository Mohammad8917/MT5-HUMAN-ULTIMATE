# Target Window Selection

**Specification ID:** INT-WINDOW-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define how the interaction workflow selects and revalidates the intended MT5 top-level window using terminal-owned identity evidence.

## Non-responsibilities
Does not independently identify the MT5 executable/process, perform window enumeration, or authorize input. 07-terminal owns terminal identity; 04-platform exposes window/process metadata; 14-safety owns authorization.

## Owner / consumers
Owner: 05-interaction for selection orchestration. Consumers: 07-terminal, 04-platform, 14-safety, 06-observation and 08-chart.

## Inputs / outputs
Inputs: terminal identity token, expected process/window generation, session snapshot, candidate window metadata and operation intent. Outputs: selected target reference or DENY/AMBIGUOUS/STALE result.

## Contract
Selection requires validated executable/process identity, PID plus creation identity, HWND association, session context and window state. Title alone is insufficient. Multiple plausible windows, child/dialog ambiguity or stale handles must be rejected unless terminal contract defines a deterministic resolution. Revalidate immediately before focus/input/capture.

## Errors / uncertainty
PID/HWND reuse, process restart, title collision, multiple terminals, inaccessible window, session change or missing metadata produces UNKNOWN and blocks interaction.

## Security / privacy
Never accept arbitrary HWND/PID from untrusted callers. Do not select secure/system windows or use hidden-window automation. Redact personal window-title details from diagnostics.

## State / concurrency
Target reference is immutable and generation-bound. A terminal/window generation change invalidates all pending authorizations and coordinate mappings.

## Lifecycle
Selection is short-lived; no permanent handle cache. Re-resolve after restart, focus loss or session change.

## Traceability
Constitution §§1–2, 5–10, 17, 22–24, 26–30, 40–41. CAP-OBS-001 primary prerequisite; CAP-INT-001 and CAP-INT-002; CAP-OPS-001.

## Tests
Correct terminal; similar title; wrong executable; two terminals; child dialog; PID reuse; HWND reuse; process restart; minimized/inaccessible window; focus theft; stale token rejected.

## Acceptance
Requires real Windows identity-collision and restart tests. CAP-OBS-001 is owned by 07-terminal/platform; this flow cannot satisfy it alone. NOT PROVEN.

## Benchmark rubric
Compare boundary/identity models with Pydantic and platform semantics with CPython; test strategy with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
