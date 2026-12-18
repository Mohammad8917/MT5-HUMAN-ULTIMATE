# Requirement — Constitution Section 10: Evidence and Audit Contract

**Requirement record ID:** OBS-REQ-SEC10  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Normative source:** docs/ENGINEERING_CONSTITUTION_2026.md, §10; related evidence requirements in PH-01.

## 1. Responsibility
Translate the normative evidence/audit rules into observation-domain requirements for traceable visual evidence and derived observations.

## 2. Requirement statement
Every observation or acceptance claim must be traceable to source evidence, a file/module and commit SHA, reproducible method, actual output, date/environment, verdict and known limitations. Evidence must distinguish PASS, FAIL, NOT PROVEN and accepted risk; missing evidence is never PASS.

## 3. Owner / consumers
Owner: 06-observation for capture/observation provenance. 15-persistence owns durable storage; 18-validation owns independent verdicts. Consumers: all domains that consume or produce evidence.

## 4. Inputs / outputs
Inputs: capture metadata, source bytes/hash, observation, transformation lineage, software versions, execution environment and test output. Outputs: immutable evidence references and auditable observation records.

## 5. Constraints
No screenshot without machine-readable provenance for Level 4 evidence; no invented timestamps, hashes, engine versions or confidence; no source-less derived observation; no raw OCR text presented as certain if ambiguous; no silent data repair; no acceptance verdict from this requirement file.

## 6. Failure behavior
Missing source, hash mismatch, stale/invalid capture, incomplete lineage, timestamp uncertainty or inaccessible evidence results in NOT PROVEN/INVALID and blocks dependent claims.

## 7. Security / privacy
Evidence is access-controlled, minimized, retained/deleted under approved policy and redacted in logs. Original evidence integrity must be verifiable.

## 8. Required tests
Capture-to-observation trace; hash verification; broken reference; timestamp and timezone semantics; lineage completeness; redaction; retention/deletion; corruption; duplicate IDs; evidence replay and audit reconstruction.

## 9. Traceability
Constitution §§6–10, 17, 22–24, 27–30, 40–41. CAP-OBS-002, CAP-VIS-001, CAP-DATA-001, CAP-VAL-001; Advanced PH-01 §4, §7 and §8.

## 10. Acceptance
Requires independent evidence reconstruction from actual target capture through observation and persisted record. Current status NOT PROVEN; release BLOCKED.

**Benchmark rubric:** OpenTelemetry Python for trace/provenance concepts, Pillow for image integrity, pytest for reproducibility. No ranking claim.
