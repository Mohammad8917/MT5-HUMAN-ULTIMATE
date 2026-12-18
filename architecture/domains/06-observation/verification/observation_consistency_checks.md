# Observation Consistency Checks

**Specification ID:** OBS-VERIFY-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release BLOCKED until all applicable CAP gates PASS.

## 1. Single responsibility
Define deterministic checks that establish whether fields and metadata within one visual observation are mutually consistent with its source frame, target identity, capture context, coordinate space, processing lineage and declared uncertainty. This file does not decide chart semantics, market structure, OCR truth, timeframe alignment or analytical usefulness.

## 2. Ownership and dependency boundary
- **Domain owner:** 06-observation.
- **Allowed consumers:** 08-chart, 09-market-data only through approved visual-evidence contracts, 10-market-structure, 11-intelligence, 15-persistence, 18-validation and 16-application.
- **Allowed dependencies:** immutable public contracts from 03-contracts; capture/target metadata from 04-platform and 07-terminal; chart identity/geometry contracts from 08-chart as reference metadata; image/OCR outputs and provenance owned by 06-observation.
- **Forbidden dependencies:** direct MT5 APIs, MQL5 bridge, external feeds, network data acquisition, chart-analysis/trading logic, direct database access, UI implementation, other domains' private modules and circular imports.
- Consistency validation is not authority to mutate source evidence or issue chart interactions.

## 3. Inputs
An immutable observation envelope contains:
- observation ID, schema version and creation metadata;
- source evidence ID and cryptographic content hash;
- target process/window identity reference and target generation;
- capture sequence, monotonic timestamp and UTC audit timestamp;
- frame dimensions, pixel format, display/scale metadata and capture region;
- coordinate-space identifier and transform/version reference;
- image-quality assessment and explicit limitations;
- OCR engine/language/configuration/version, if OCR was used;
- field-level OCR text, normalized value, confidence/quality metadata and bounding region;
- processing-lineage reference and ordered transformation stages;
- observation-policy version and applicable freshness verdict;
- explicit missing, unreadable, ambiguous, conflicting and unsupported-field markers.

Optional fields must be absent or explicitly UNKNOWN; fabricated defaults are forbidden. A consumer may not silently fill missing source facts from its own state.

## 4. Outputs
Return an immutable ObservationConsistencyReport containing report ID/schema version, source observation ID/evidence hash, verdict, stable reason codes and field/path references, checks executed/not executed with reasons, source/target/coordinate generation comparisons, freshness/lineage references, severity and downstream-use restrictions, validator/policy versions, timestamp and correlation/trace reference.

Verdict is one of:
- CONSISTENT
- INCONSISTENT
- INCOMPLETE
- UNKNOWN

CONSISTENT means only that specified internal invariants passed. It does not mean OCR content is true, the chart is correctly interpreted, or the observation is fit for every consumer. Consumers must apply their own domain acceptance rules.

## 5. Mandatory consistency invariants

### 5.1 Evidence identity and integrity
- Source evidence ID resolves to one immutable evidence record.
- Recorded content hash matches captured bytes or an explicitly defined canonical representation.
- Derived observation and OCR outputs reference the same source evidence lineage.
- Missing evidence, hash mismatch, ambiguous evidence reference or altered source bytes yields INCONSISTENT or UNKNOWN with a reason code; never silently repair.

### 5.2 Target and generation consistency
- Target process/window identity and generation match the capture record.
- Process restart, HWND/window-generation change, terminal target switch or capture-source change invalidates prior target-bound observations for current-state use.
- Conflicting target identity metadata yields INCONSISTENT; unavailable identity yields UNKNOWN.
- Target identity match does not prove that visible content is the intended chart; chart identity remains an 08-chart responsibility.

### 5.3 Time and ordering consistency
- Capture monotonic time precedes or equals processing start and report creation in the same monotonic clock domain.
- UTC timestamps are audit metadata; wall-clock jumps must not override monotonic elapsed-time ordering.
- Capture sequence is valid for its target stream. A duplicate image may have a new capture event but must not receive a fabricated sequence or timestamp.
- Out-of-order worker completion must not rewrite capture order.
- Future, missing, regressing or cross-clock-incomparable timestamps produce UNKNOWN or INCONSISTENT as appropriate.

### 5.4 Geometry and coordinate consistency
- Region bounds are valid relative to source-frame dimensions and declared coordinate convention.
- OCR bounding boxes are within declared image/region coordinate space, allowing only documented rounding tolerance.
- Every transform declares source space, destination space, transform version and relevant display/DPI/scale generation.
- A transform from an earlier display, window, chart or viewport generation is not reusable after geometry changes.
- A valid image-space box is not automatically a valid chart time/price coordinate; chart projection is owned by 08-chart.

### 5.5 OCR and field consistency
- OCR text, normalized value, language, engine version and bounding region retain a direct source reference.
- Normalization is deterministic and versioned; raw OCR output remains distinguishable from normalized interpretation.
- Confidence values have a declared scale and semantics. They are not calibrated probabilities unless calibration evidence exists.
- Conflicting OCR candidates remain ambiguous; a selected value requires a declared selection rule and trace.
- Missing or unreadable text remains UNKNOWN; no interpolation from neighboring UI elements or prior observations.
- Symbol/timeframe labels, if observed, are visual claims only and require downstream chart-identity verification before being treated as authoritative.

### 5.6 Processing-lineage consistency
- Lineage starts from the exact source evidence ID/hash.
- Every transform stage has ordered input/output references, parameter fingerprint, software/engine version and execution status.
- A failed or missing stage cannot be represented as completed.
- Final observation hash/reference matches the output recorded by the last completed stage.
- Incomplete lineage prevents CONSISTENT when the missing stage is required by the observation type.

### 5.7 Quality, freshness and uncertainty consistency
- A frame rejected by integrity or freshness policy cannot produce a current/valid observation.
- Image-quality limitations propagate to affected OCR fields and observation-level verdicts.
- Low-quality, occluded, cropped, unreadable, unsupported or contradictory evidence remains explicit.
- A confidence score cannot override failed integrity, identity, freshness or lineage invariants.
- Report distinguishes INCOMPLETE (required information/check absent), UNKNOWN (cannot determine) and INCONSISTENT (contradiction or invariant violation).

## 6. Verdict precedence and downstream restrictions
Apply fail-closed precedence:
1. Proven evidence/hash contradiction → INCONSISTENT.
2. Proven target, generation, geometry or temporal contradiction → INCONSISTENT.
3. Required evidence/check/lineage missing → INCOMPLETE.
4. Required state cannot be determined → UNKNOWN.
5. All declared observation-level invariants pass → CONSISTENT.

Precedence selects the top-level verdict but must not discard other findings.

- **INCONSISTENT:** reject for all current-state analytical use; retain only under approved diagnostic/audit policy.
- **INCOMPLETE:** no consumer may treat missing fields as verified; independent fields may be used only if the consumer contract permits and records the limitation.
- **UNKNOWN:** abstain from any operation requiring the unknown fact.
- **CONSISTENT:** eligible only for downstream domain-specific validation; not general approval.

No verdict grants permission for mouse/keyboard actions, drawing changes or trading-related actions.

## 7. Errors, security and privacy
Malformed envelopes, unsupported schema versions and invalid references produce typed validation errors, not uncaught partial success. Validator failure is not a consistency PASS; return an explicit unavailable/failed evaluation state.

Prevent oversized metadata, pathological OCR text, deeply nested structures and unbounded diagnostic accumulation. Logs contain reason codes/evidence references, not raw screenshots or unnecessary OCR payloads. Evidence access, retention, redaction and deletion follow approved privacy policy. Hashes provide integrity comparison, not authenticity by themselves; source identity and protected evidence storage remain necessary.

## 8. State, concurrency and lifecycle
The evaluator is pure with respect to immutable input and versioned policy wherever possible. It must not mutate evidence, observation envelopes or shared OCR state.

Concurrent evaluations of the same observation produce equivalent verdicts/reason codes for identical validator/policy versions. Cache keys include observation hash, schema version, validator version and policy version. Cache entries are invalidated when any of those versions or source generations change.

Cancellation, timeout and dependency failure yield an explicit non-PASS result. The validator owns no OS handles, capture workers or persistent database connection; persistence is delegated through 15-persistence ports.

## 9. Error taxonomy
At minimum distinguish:
- EVIDENCE_NOT_FOUND
- EVIDENCE_HASH_MISMATCH
- TARGET_IDENTITY_MISMATCH
- TARGET_GENERATION_STALE
- CAPTURE_TIME_INVALID
- CAPTURE_SEQUENCE_INVALID
- FRAME_GEOMETRY_INVALID
- COORDINATE_SPACE_MISMATCH
- OCR_REGION_OUT_OF_BOUNDS
- OCR_PROVENANCE_MISSING
- OCR_VALUE_CONFLICT
- LINEAGE_INCOMPLETE
- FRESHNESS_REJECTED
- QUALITY_GATE_FAILED
- SCHEMA_UNSUPPORTED
- VALIDATOR_UNAVAILABLE
- EVALUATION_CANCELLED
- EVALUATION_TIMEOUT

Each error includes stable code, severity, affected field/path, evidence reference, safe diagnostic and retryability classification. Retryability does not imply old evidence becomes fresh.

## 10. Traceability
- **Primary capabilities:** CAP-VIS-001 (image assessment/OCR/visual observations) and CAP-OBS-002 (fresh visual capture).
- **Prerequisite/supporting capabilities:** CAP-OBS-001 (target identity), CAP-CHART-001/002 (downstream chart identity/geometry consumers), CAP-DATA-001 (evidence persistence), CAP-OPS-001 (lifecycle), CAP-QUAL-001 (quality), CAP-VAL-001 (independent validation).
- **Primary requirement:** 06-observation/requirements/section-10-evidence-and-audit-contract/requirement.md.
- **Related requirements:** capture freshness, frame integrity, region/coordinate contract, image quality/resource bounds, OCR semantics, provenance and processing-lineage requirements in this domain.
- **Governing documents:** Engineering Constitution 2026 §§6–10, 17, 22–24, 27–30, 40–41; PH-01 Capability Acceptance Matrix §§1–3 and CAP-OBS-002/CAP-VIS-001; Advanced Market Structure specification §2 for evidence-source restrictions.
- Exact 41-section requirement IDs and contract IDs must be resolved in the central traceability register before implementation acceptance. This specification does not invent a numeric requirement ID.

## 11. Required tests
**Unit/property:** evidence ID/hash match, mismatch and missing; target identity/generation/restart; monotonic ordering and wall-clock jumps; frame bounds/crop offsets/DPI scaling; negative/out-of-frame OCR boxes; locale/Unicode; raw/normalized distinction; ambiguous candidates; confidence-scale validation; complete/partial/reordered/failed lineage; verdict precedence; deterministic output; fuzz malformed dimensions, metadata, OCR strings and schema versions.

**Integration/target:** capture → image processing → OCR → provenance → consistency report with original evidence hash; window move/resize and display/DPI change; target restart and stale-coordinate invalidation; low-quality/occluded screenshots; conflicting OCR; corrupt/truncated images; unavailable OCR engine; cancellation; persistence failure. Real Windows/MT5 captures are mandatory for target claims; mocks prove validator logic only.

**Negative/safety:** no hidden market-data source or MT5 API access; no inference of unseen candles, ticks, depth, order book or volume-at-price; no promotion of UNKNOWN/INCOMPLETE/INCONSISTENT to PASS through defaults or confidence scores; no validator output can invoke or authorize chart interaction or order-related UI action.

## 12. Acceptance evidence
Required: immutable representative visual corpus with hashes; schema/policy versions; expected verdict/reason-code annotations; unit/property/fuzz reports; end-to-end target traces; OCR engine/version and locale metadata; geometry/DPI evidence; independent validation report tied to exact commit/build.

Thresholds for OCR accuracy, confidence calibration, geometry tolerance, latency and resource usage remain OPEN until corpus, target environment, measurement protocol and acceptance rationale are approved.

Acceptance is NOT PROVEN until CAP-VIS-001 and CAP-OBS-002 applicable gates PASS with independent evidence. A consistent envelope is not proof of correct market interpretation or Level 4 capability.

## 13. Benchmark rubric
Use Pillow for image format/geometry handling, CPython for deterministic data and concurrency semantics, Pydantic for strict boundary/schema validation patterns, pytest for property/negative/fault tests, and OpenTelemetry Python for trace/provenance conventions. Apply only relevant practices; this is not a global ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
