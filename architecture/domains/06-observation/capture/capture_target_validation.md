# Capture Target Validation

**Specification ID:** OBS-CAP-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Validate that a capture request is bound to the currently intended visible terminal/window target and remains valid at capture time.

## Non-responsibilities
Does not independently discover terminal identity, authorize interaction, or select a chart among ambiguous panes. 07-terminal owns terminal identity; 04-platform owns OS window metadata.

## Owner / consumers
Owner: 06-observation for evidence-target binding. Consumers: 04-platform capture adapter, 07-terminal identity provider, 08-chart and 16-application.

## Inputs / outputs
Inputs: target identity token, process/window generation, session/display snapshot, requested surface and capture timestamp. Output: VALID_TARGET or DENY/STALE/UNKNOWN with evidence references.

## Contract
A capture must be bound to the intended process/window generation and approved visible surface. PID/HWND/title alone are insufficient when ambiguity exists. Revalidate generation immediately before and after capture; if target changes during capture, discard the frame or mark it invalid. Capture success from the wrong surface is failure.

## Errors / uncertainty
Process exit/restart, HWND reuse, multiple terminals, child dialog ambiguity, session lock/disconnect, target mismatch or missing metadata produces UNKNOWN and blocks observation.

## Security / privacy
Do not capture unrelated windows or secure desktop. Target token cannot be supplied or altered by untrusted callers. Redact personal window metadata from logs.

## State / concurrency
Target validation snapshot is immutable and generation-bound. A generation change invalidates in-flight requests.

## Lifecycle
Validation occurs for each capture or within an explicitly bounded lease; no indefinite trust in cached target identity.

## Traceability
Constitution §§2, 6–10, 17, 22–24, 27–30, 40–41. CAP-OBS-001 primary identity prerequisite; CAP-OBS-002 capture binding; CAP-OPS-001.

## Tests
Wrong process; similar title; multiple MT5 windows; stale PID/HWND; process restart during capture; session switch; locked/disconnected desktop; target changed between pre/post checks; unexpected child dialog; unknown state denies.

## Acceptance
Requires real Windows/MT5 target collision and restart tests. NOT PROVEN.

## Benchmark rubric
Compare validation contracts with Pydantic and platform behavior with CPython; fault tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
