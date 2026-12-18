# Frame Integrity Validation

**Specification ID:** OBS-CAP-005  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Validate captured image payload integrity and metadata consistency before any image processing or observation extraction.

## Non-responsibilities
Does not assess semantic image quality, perform OCR, prove target identity by itself, or persist the frame.

## Owner / consumers
Owner: 06-observation. Consumers: image quality assessment, OCR pipeline and 15-persistence through evidence contracts.

## Allowed / forbidden dependencies
Allowed: typed capture result, approved image decoder/metadata parser and resource limits. Forbidden: trusting filename/extension alone; decoding unbounded input; silently repairing corrupt data; external image fetch.

## Inputs / outputs
Inputs: frame bytes/reference, declared format, dimensions, pixel mode, byte length, hash, capture metadata and decoder version. Outputs: VALID, INVALID or UNKNOWN integrity verdict plus normalized metadata.

## Contract
Verify byte length, supported format, dimensions, pixel count, pixel mode, hash and metadata consistency. Decoder must reject malformed/truncated data and unsupported formats according to an explicit policy. A successful decode does not prove visual correctness or target identity.

## Errors / uncertainty
Hash mismatch, truncated stream, malformed header, dimension mismatch, unsupported pixel format, decoder failure or metadata contradiction yields INVALID/UNKNOWN. No silent substitution with blank image.

## Security / privacy
Protect against decompression bombs, integer overflow, extreme aspect ratio, malformed metadata and parser vulnerabilities. Bound CPU/memory/time; update decoder dependencies under supply-chain policy.

## State / concurrency
Input bytes are immutable during validation. Decoder instances/configuration must be thread-safe or instance/process isolated; no global mutable image settings.

## Lifecycle
Temporary decoded buffers are released deterministically and not retained beyond the approved processing scope.

## Traceability
Constitution §§6–10, 8, 22–24, 27–30, 40–41. CAP-OBS-002 and CAP-VIS-001; CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Valid formats; corrupt/truncated bytes; hash mismatch; zero/negative dimensions; huge pixel count; extreme aspect ratio; decompression bomb; unsupported color mode; metadata mismatch; decoder timeout; concurrent validation; memory release.

## Acceptance
Requires fuzz/property tests, security review and representative real MT5 capture fixtures. NOT PROVEN.

## Benchmark rubric
Compare decoder safety and image handling with Pillow; runtime tests with CPython and pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
