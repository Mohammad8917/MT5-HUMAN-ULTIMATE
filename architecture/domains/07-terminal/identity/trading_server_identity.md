# Trading Server Identity

**Specification ID:** TERM-ID-005  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Represent the trading-server label visibly displayed by the selected MT5 terminal, including uncertainty and provenance, without claiming server authentication or network reachability.

## Non-responsibilities
Does not connect to a server, resolve DNS, query broker endpoints, authenticate, validate credentials, read account details or assess trading conditions.

## Owner and consumers
Owner: 07-terminal. Consumers: terminal snapshot, broker connection-state classifier, diagnostics and validation. Depends on current TerminalIdentity and fresh visual evidence from 06-observation. No external network or broker dependencies.

## Data contract
TradingServerIdentityObservation includes observation ID, terminal instance/generation, raw displayed server label, optional normalized label, evidence ID/hash, source UI region, capture time, OCR engine/version, locale, confidence scale, ambiguity status and policy version. Status values: OBSERVED, AMBIGUOUS, MISSING, UNKNOWN, STALE.

## Rules
- The server label is a UI observation, not proof that the terminal is connected to that server.
- Do not infer the server from broker branding, account type, executable name or a prior session.
- Do not merge server identity with broker identity; they are separate evidence records.
- Similar labels remain distinct unless a reviewed, versioned alias policy establishes equivalence.
- A terminal restart or generation change invalidates prior server observations for current state.
- A displayed server label must never be used to select or change an account/server automatically.

## Errors and uncertainty
Missing, truncated, ambiguous, conflicting, stale, unsupported-locale or target-mismatched text yields non-success status. Preserve raw and normalized values separately.

## Security and privacy
Exclude account/login numbers, credentials and tokens. Redact neighboring account-sensitive fields. Treat UI text as untrusted input.

## State and lifecycle
Immutable per capture. Superseding observations preserve lineage. Freshness expiry and generation invalidation are mandatory.

## Traceability
CAP-OBS-001, CAP-VIS-001, supporting CAP-OBS-002, CAP-QUAL-001 and CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section requirement IDs to be resolved centrally.

## Tests and acceptance
Test multiple server labels, similar names, locale variations, ambiguous OCR, missing/occluded region, stale capture, restart, broker/server distinction and privacy redaction. Real terminal UI fixtures required. Acceptance NOT PROVEN.

## Benchmark rubric
Compare validation/normalization with Pydantic, visual provenance with Pillow and OpenTelemetry Python, and negative tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.