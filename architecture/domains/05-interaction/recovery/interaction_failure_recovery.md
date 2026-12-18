# Interaction Failure Recovery

**Specification ID:** INT-RECOVERY-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define the cross-action recovery sequence after an interaction failure, timeout, cancellation, target change or uncertain input delivery.

## Non-responsibilities
Does not decide analytical recovery, modify chart state automatically, restore user objects, or bypass a fresh authorization. 14-safety owns policy; each domain owns its state reconciliation.

## Owner / consumers
Owner: 05-interaction. Consumers: 14-safety, 07-terminal, 08-chart, 06-observation, 13-drawing and 16-application through contracts.

## Inputs / outputs
Inputs: action correlation, dispatch result, target/window/session state, precondition and postcondition, fresh capture, cancellation reason and resource health. Outputs: VERIFIED_SAFE, RETRY_PROPOSAL, MANUAL_REVIEW, FAILED or UNKNOWN.

## Recovery protocol
Stop all dependent actions; retain immutable pre-action and dispatch evidence; revalidate session/process/window/chart identity; obtain fresh capture; classify whether the action occurred, did not occur or remains unknown; reconcile domain state; require a new proposal and approval before any retry/correction. Recovery must not infer that timeout means no side effect.

## Errors / uncertainty
If capture or identity cannot be verified, state remains UNKNOWN. Repeated failure, unexpected dialog, user intervention, terminal restart or partial input escalates to manual review. No retry loop.

## Security / privacy
Recovery cannot expand the allowlist or bypass human confirmation. No order action. Preserve evidence with access/retention controls and redact sensitive screen details.

## State / concurrency
One recovery coordinator per target/action correlation. New user actions invalidate stale recovery context. No concurrent compensating action against an unknown state.

## Lifecycle
Recovery is bounded by deadline and retry budget (default no automatic retry). Final report includes unresolved state and blocked dependent operations.

## Traceability
Constitution §§1–2, 5–10, 22–24, 26–30, 31–34, 40–41. CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-OBS-001/002; drawing recovery also CAP-DRAW-001.

## Tests
Dropped/duplicated input; focus theft; wrong window; stale screenshot; terminal restart; modal dialog; user manual action; timeout after delivery; capture unavailable; policy failure; recovery deadline; prove UNKNOWN blocks subsequent action.

## Acceptance
Requires fault-injected end-to-end Windows/MT5 runs with evidence lineage. NOT PROVEN.

## Benchmark rubric
Compare explicit result models with Pydantic and fault-injection design with pytest; trace correlation with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
