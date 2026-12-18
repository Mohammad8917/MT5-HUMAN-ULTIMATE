# Broker Connection State

**Specification ID:** TERM-CONN-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the observable state model for the broker/server connection as presented by the MT5 terminal UI. This record describes only what can be established from approved visual evidence; it does not create, repair or authenticate a broker connection.

## Non-responsibilities
No network probing, broker API, MT5 Python API, MQL5 bridge, credential validation, login automation, account access, trading permission decision or market-data acquisition.

## Owner and dependencies
Owner: 07-terminal. Consumers: 16-application, 06-observation, 18-validation and approved diagnostics. Allowed dependencies: 03-contracts, terminal identity/snapshot contracts in this domain, and fresh evidence from 06-observation. Forbidden: direct OS APIs (04-platform owns adapters), external network clients, secrets stores, direct persistence and trading modules.

## Input and output
Input: immutable terminal snapshot reference, capture/evidence ID, observed connection indicator/text, terminal identity/generation, observation timestamp and OCR/visual uncertainty. Output: immutable BrokerConnectionState with status, evidence references, observed label, confidence semantics, freshness, reason codes and policy version.

Statuses: CONNECTED_AS_DISPLAYED, DISCONNECTED_AS_DISPLAYED, CONNECTING_AS_DISPLAYED, UNKNOWN, CONFLICTING. These are visual classifications, not proof of broker-side session validity.

## Invariants
- A connection status is never inferred from the presence of a chart alone.
- UI text/icon interpretation must retain source region and raw observation.
- Missing, stale, occluded or conflicting indicators produce UNKNOWN/CONFLICTING.
- A previous CONNECTED_AS_DISPLAYED value expires when target generation changes or freshness policy fails.
- Broker name/server label is not an authenticated identity.
- This state cannot authorize interaction, data extraction or any trade-related action.

## Errors and uncertainty
Distinguish terminal unavailable, status region missing, OCR ambiguity, stale frame, contradictory indicators, unsupported terminal layout and snapshot-generation mismatch. Never default to connected.

## Security and privacy
Do not retain account identifiers, login names or credential material unless a separately approved privacy contract explicitly requires them. Redact sensitive UI fields in diagnostics. No passwords or tokens enter this record.

## State and lifecycle
Immutable per observation. New capture creates a new state record; no in-place mutation. Cache invalidation follows terminal generation and evidence freshness.

## Traceability
CAP-OBS-001 (identity prerequisite; shared with 04-platform), CAP-OBS-002 (fresh capture), CAP-VIS-001 (visual/OCR evidence), CAP-OPS-001, CAP-VAL-001. Contracts: CT-WIN-001 and CT-ENG-001. Requirement linkage: terminal identity/discovery and evidence/audit sections of the normative 41-section set; exact section IDs must be resolved in the central traceability register.

## Tests and acceptance
Test all visible states, absent/ambiguous labels, stale frames, target restart, locale/theme/layout changes, conflicting indicators and redaction. Real Windows/MT5 build evidence is required for supported-layout claims; mocks prove classifier behavior only. Acceptance NOT PROVEN.

## Benchmark rubric
Compare state modeling and uncertainty handling with Pydantic validation patterns, pytest negative tests and OpenTelemetry evidence correlation. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.