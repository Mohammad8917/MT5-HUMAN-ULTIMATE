# Terminal Build Metadata

**Specification ID:** TERM-META-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define the normalized, provenance-linked record of the MT5 product/build identity used to scope compatibility and target-runtime acceptance.

## Non-responsibilities
Does not download updates, query vendor endpoints, install/upgrade MT5, infer support from marketing claims or guarantee compatibility based on a version string alone.

## Owner and consumers
Owner: 07-terminal. Consumers: terminal identity, compatibility policy, 16-application and 18-validation. Allowed sources: approved executable metadata and visible terminal UI observations via 04-platform/06-observation ports. Forbidden: unapproved network calls, MT5 Python API, MQL5 bridge, registry/filesystem crawling outside approved adapter policy and direct persistence.

## Data contract
TerminalBuildMetadata includes product name, vendor/product identity, version string, build number if observed, executable file identity/hash, signature verification disposition, source kind, source evidence/reference, observation timestamp, locale if available, adapter version and completeness status.

Every field states its source. UI-reported version and executable file metadata remain separate observations; disagreement is a conflict, not a value to merge silently.

## Rules
- Unknown or missing build number remains UNKNOWN.
- A version string alone does not prove a specific binary or installation.
- Build metadata is bound to the exact process/executable identity and terminal generation.
- Updates/replacements invalidate compatibility decisions tied to the previous executable hash.
- Unsupported/unverified builds fail closed for capabilities requiring target-specific proof.
- No online update check is part of this contract.

## Errors and uncertainty
Malformed version, unreadable metadata, signature check unavailable, hash mismatch, conflicting UI/executable values and adapter timeout are explicit outcomes. No guessed version parsing.

## Security and privacy
Treat executable path and metadata as untrusted input. Avoid logging full user paths. Do not access credentials or account files.

## State and lifecycle
Immutable per executable identity/generation. Revalidation after binary change creates a new metadata record and compatibility evaluation.

## Traceability
CAP-OBS-001, CAP-QUAL-001, CAP-VAL-001; CAP-OPS-001 for update/restart invalidation. Contract CT-WIN-001 and CT-ENG-001. Exact 41-section compatibility/evidence IDs to be mapped centrally.

## Tests and acceptance
Test version formats, missing build, conflicting sources, binary replacement, signature states, path aliases, unsupported product and stale cache invalidation. Target evidence required for supported build declarations. Acceptance NOT PROVEN.

## Benchmark rubric
Compare strict version/data modeling with Pydantic, runtime metadata handling with CPython and reproducible validation with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.