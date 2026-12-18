# OCR Language and Locale Policy

**Specification ID:** OBS-OCR-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define how OCR language packs, locale assumptions, character sets and language-specific processing are selected and recorded for visible MT5 UI text.

## Non-responsibilities
Does not translate UI text, infer a missing symbol, own OS locale policy, or determine market meaning from recognized strings.

## Owner / consumers
Owner: 06-observation. Consumers: OCR adapter, 04-platform locale policy, 08-chart identity parsing and diagnostics.

## Allowed / forbidden dependencies
Allowed: configured language set, verified OCR engine/language data and locale metadata. Forbidden: implicit OS-default language assumption; silently switching languages based on guessed content; external translation/network services; global mutable OCR engine configuration.

## Inputs / outputs
Inputs: frame/region, declared OCR language set, engine/version, locale metadata and preprocessing profile. Outputs: recognized text candidates with language/config provenance and explicit uncertainty.

## Contract
Every OCR result records language model(s), engine/version, configuration and source region. Unsupported language or missing trained data returns an explicit unavailable status. Persian/Arabic and mixed-script support is not assumed unless language data and corpus evidence prove it. Unicode normalization must preserve the raw recognized text and a separately recorded normalized form.

## Errors / uncertainty
Missing language pack, ambiguous script, mixed locale, unsupported glyph, conflicting OCR engines or low confidence yields UNKNOWN/AMBIGUOUS. No automatic symbol/timeframe substitution.

## Security / privacy
OCR output is untrusted text; protect against Unicode confusables, bidi controls and log injection. Do not expose sensitive screen text in telemetry.

## State / concurrency
Engine and language configuration are instance-scoped or process-isolated. No runtime mutation of shared global language settings.

## Lifecycle
Language data version and availability are checked at startup/health probe. Engine resources are closed deterministically; model files have integrity/provenance checks.

## Traceability
Constitution §§4–10, 17, 22–24, 27–30, 40–41. CAP-VIS-001 primary; CAP-QUAL-001 and CAP-VAL-001 supporting.

## Tests
All declared languages; missing pack; mixed scripts; Persian/Arabic digits; bidirectional text; Unicode normalization; confusables; unsupported glyphs; engine mismatch; concurrent locale isolation; OCR output abstention.

## Acceptance
Requires target MT5 locale corpus, language-pack integrity and independently labeled OCR evaluation. Do not claim language support without evidence. NOT PROVEN.

## Benchmark rubric
Compare runtime and Unicode behavior with CPython; image/OCR input handling with Pillow; test coverage with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
