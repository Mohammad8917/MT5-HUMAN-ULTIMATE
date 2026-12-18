# Broker Identity

**Specification ID:** TERM-ID-004  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Represent the broker/provider identity as a visual, evidence-qualified label observed in the selected terminal UI, without claiming cryptographic or server-side authentication.

## Non-responsibilities
Does not authenticate a broker, validate credentials, query broker services, connect to a server, infer regulatory status or determine whether an account is safe to trade.

## Owner and consumers
Owner: 07-terminal. Consumers: terminal snapshot, diagnostics and 18-validation. Depends on fresh 06-observation evidence and terminal identity contracts. Forbidden: network/broker APIs, MT5 Python API, MQL5 bridge, credentials, account state and trading logic.

## Data contract
BrokerIdentityObservation contains observation ID, terminal generation, raw visible label, normalized display label (if deterministic), source evidence ID/hash, UI region, capture time, OCR engine/version, confidence scale, locale, ambiguity markers and status: OBSERVED, AMBIGUOUS, MISSING, UNKNOWN. The original visible text is preserved separately from normalized display text.

## Rules
- A broker name shown in a title bar or dialog is only a displayed claim.
- Never infer broker identity from a logo, color scheme, server name or executable filename alone.
- Do not merge broker/provider names with trading-server identity; they are separate records.
- Similar names and aliases remain distinct unless a reviewed alias registry with provenance exists.
- Stale or conflicting observations are not current identity.
- Broker identity does not prove that the terminal is connected or authenticated.

## Errors and uncertainty
OCR ambiguity, missing label, unsupported locale, truncation, conflicting windows and target-generation mismatch produce explicit non-success status. No guessed normalization.

## Security and privacy
Exclude account numbers, login names, passwords and tokens. Redact sensitive title fragments. Treat visible labels as untrusted text.

## State and lifecycle
Immutable per evidence observation; superseding observations retain lineage. Invalidate current-use status when target generation changes or freshness expires.

## Traceability
CAP-OBS-001 and CAP-VIS-001; supporting CAP-OBS-002, CAP-QUAL-001 and CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Requirement linkage: terminal identity and visual evidence/audit requirements in the normative 41-section set; exact IDs to be resolved centrally.

## Tests and acceptance
Test exact, aliased, ambiguous, missing, truncated, spoof-like and locale-varied labels; multiple MT5 windows; stale evidence; target restart; privacy redaction. Real MT5 UI fixtures required for layout/locale claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare schema and normalization boundaries with Pydantic, image/OCR evidence handling with Pillow and trace provenance with OpenTelemetry Python. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.