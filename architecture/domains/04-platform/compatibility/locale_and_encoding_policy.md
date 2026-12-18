# Locale and Encoding Policy

**Specification ID:** PLAT-COMPAT-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## 1. Single responsibility
Define deterministic locale, text-encoding, Unicode and numeric-format boundaries for platform-facing inputs and outputs.

## 2. Non-responsibilities
Does not translate product UI, infer trading semantics from localized text, select a language for the user, own OCR language models, or normalize market symbols/prices without a domain contract.

## 3. Owner and consumers
Owner: 04-platform. Consumers: Windows adapters, configuration, observation/OCR adapters, logging, persistence adapters and presentation through explicit contracts.

## 4. Allowed / forbidden dependencies
Allowed: standard-library Unicode/locale primitives compatible with the approved Python baseline; explicit configuration and contract types. Forbidden: process-global locale mutation during runtime; implicit system-default encoding; locale-dependent parsing in domain logic; lossy replacement of unknown characters; silent decimal/thousands-separator guessing.

## 5. Inputs / outputs
Inputs: OS locale metadata, explicitly configured UI locale, byte streams with declared encoding, and text values from OCR/platform APIs. Outputs: validated Unicode text, explicit locale metadata, or a typed decoding/format ambiguity result. Raw bytes must retain provenance until decoding succeeds.

## 6. Contracts and data model
Represent encoding name, locale identifier, source, normalization form, and decode status explicitly. UTF-8 is the default for project-owned text files and interchange where the protocol specifies UTF-8. Any external encoding must be declared or detected through a bounded, evidence-bearing adapter policy; heuristic detection is never treated as certainty.

Numeric display parsing must distinguish source text from normalized numeric value and retain locale and parsing rule version. OCR text alone is not authoritative evidence of a symbol, price or timeframe.

## 7. Errors and uncertainty
Invalid byte sequence, unknown encoding, ambiguous locale, unsupported normalization, or ambiguous numeric separators returns a typed failure/uncertain result. Never silently drop, replace or reinterpret characters in a way that changes identifiers or values.

## 8. Security and privacy
Guard against Unicode confusables, bidirectional control characters, path separator lookalikes, control characters and log injection. Preserve original evidence securely where required; escape untrusted text for logs and UI. Do not include secrets or sensitive screenshot text in diagnostics.

## 9. State and concurrency
No mutable process-global locale state. Locale and encoding policies are immutable per operation or injected service instance. Concurrent operations must not affect each other's parsing behavior.

## 10. Lifecycle
Encoding streams and decoders must have bounded input sizes, explicit ownership and deterministic closure. Partial decode must not be mistaken for complete input.

## 11. Traceability
Constitution §§4–6, 8–10, 19, 23–24 and 27–30. Supporting CAPs: CAP-OBS-002, CAP-VIS-001, CAP-QUAL-001, CAP-VAL-001 where text provenance or deterministic diagnostics apply. These are supporting links, not ownership transfer.

## 12. Required tests
Test valid/invalid UTF-8; BOM handling where applicable; non-Latin scripts; Persian/Arabic characters and digits; bidirectional controls; combining marks; confusables; newline/control injection; locale changes during concurrent work; ambiguous decimal/group separators; round-trip guarantees; oversized and truncated byte streams.

## 13. Acceptance evidence
Provide deterministic unit/property tests, adapter contract tests, platform locale matrix, reproducible fixtures, and security review. No locale support claim without recorded OS/locale/encoding tuple.

## 14. Benchmark rubric
Compare Unicode correctness and deterministic text handling with CPython and Pillow; compare test design with pytest. This is a domain-relevant review rubric, not a global ranking claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. Release BLOCKED until applicable compatibility and security gates pass.
