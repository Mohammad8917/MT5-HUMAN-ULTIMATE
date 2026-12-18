# Processing Lineage Record

**Specification ID:** OBS-PROV-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Record each transformation applied between captured frame bytes and derived observations so the result can be reproduced or audited.

## Non-responsibilities
Does not own OCR engine implementation, decide semantic interpretation, or guarantee deterministic output from inherently nondeterministic components.

## Owner / consumers
Owner: 06-observation. Consumers: OCR/image pipeline, 15-persistence, 18-validation and downstream observation consumers.

## Inputs / outputs
Inputs: source evidence ID/hash, ordered preprocessing stages, parameters, library/engine versions, runtime environment, output hashes and timestamps. Output: immutable lineage chain with stage status and uncertainty.

## Contract
Every transformation stage records stable stage ID/version, input/output reference or hash, parameter fingerprint, software/dependency version, execution status and deterministic/reproducibility classification. Order is explicit. Any missing stage or unrecorded parameter makes the chain incomplete. Derived outputs must retain the original capture reference.

## Errors / uncertainty
Missing input/output hash, stage failure, parameter mismatch, engine version drift or incomplete order yields NOT PROVEN. No claim of reproducibility where required environment details are absent.

## Security / privacy
Do not store secrets or raw sensitive content in parameter manifests. Protect lineage records against tampering and apply retention/access policy.

## State / concurrency
Lineage is append-only/versioned. Concurrent processing branches receive distinct IDs; no mutable shared stage list.

## Lifecycle
Lineage begins at capture and closes when the observation result is finalized or failed. Partial lineage remains marked incomplete and is never presented as complete.

## Traceability
Constitution §§6–10, 17, 22–24, 27–30, 40–41; Advanced PH-01 §4 and §7. CAP-VIS-001, CAP-OBS-002, CAP-DATA-001, CAP-VAL-001.

## Tests
Stage ordering; parameter fingerprint; dependency version drift; output hash; failed stage; partial lineage; concurrent branch identity; deterministic replay; nondeterministic engine declaration; missing original capture.

## Acceptance
Requires reproducibility/lineage audit on representative real MT5 fixtures. NOT PROVEN.

## Benchmark rubric
Compare provenance with OpenTelemetry Python and image processing reproducibility with Pillow; contract tests with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
