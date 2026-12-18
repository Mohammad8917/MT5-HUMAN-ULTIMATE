# Terminal Version and Locale Resolution

**Specification ID:** TERM-META-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN.

## Responsibility
Define deterministic normalization and conflict handling for terminal version/build and UI locale observations from multiple approved sources.

## Non-responsibilities
Does not change system locale, terminal language, keyboard layout, install language packs or infer locale from user identity.

## Owner and dependencies
Owner: 07-terminal. Consumers: compatibility policy, OCR configuration in 06-observation, diagnostics and 18-validation. Depends on TerminalBuildMetadata and fresh UI evidence. Forbidden: direct OS locale mutation, network lookup, MT5 Python API, MQL5 bridge and user-profile inference.

## Resolution contract
Return a VersionLocaleResolution containing source observations, normalized version components where parsing is unambiguous, locale identifier and script if observed, resolution status (RESOLVED, PARTIAL, CONFLICTING, UNKNOWN), normalization policy version and evidence references.

## Rules
- Preserve raw version and locale strings alongside normalized forms.
- Parse only documented/validated version formats; unknown suffixes are retained, not discarded.
- Prefer neither executable metadata nor UI text by default; source precedence must be explicitly versioned and appropriate to the field.
- If authoritative sources disagree, return CONFLICTING until independently resolved.
- Locale is not inferred from the user's name, location or OS default when terminal UI evidence is absent.
- OCR language selection may consume the locale observation but remains owned by 06-observation.
- Locale/version resolution cannot claim target compatibility; compatibility requires separate tested policy.

## Errors and uncertainty
Unsupported format, invalid locale tag, mixed scripts, missing source, stale evidence and conflicting values remain explicit. No silent fallback to English or a presumed broker locale.

## Security and privacy
No personal locale profiling. Avoid storing keyboard/input data. Treat UI strings as untrusted.

## State and lifecycle
Pure deterministic resolution over immutable observations and a versioned policy. A new build/generation invalidates cached resolution.

## Traceability
CAP-OBS-001, CAP-VIS-001 (locale evidence consumed by OCR), CAP-QUAL-001, CAP-VAL-001. Contracts CT-WIN-001 and CT-ENG-001. Exact 41-section compatibility/locale requirements to be mapped centrally.

## Tests and acceptance
Test valid/invalid version formats, suffixes, source conflict, missing values, locale tags, Unicode scripts, OCR locale mismatch, generation invalidation and deterministic repeatability. Real MT5 UI locale evidence required for support claims. Acceptance NOT PROVEN.

## Benchmark rubric
Compare parsing and validation with Pydantic, Unicode/runtime behavior with CPython and fixture-driven testing with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. **Release:** BLOCKED.