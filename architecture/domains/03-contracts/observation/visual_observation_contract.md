# CTR-021 — قرارداد مشاهده بصری

**File:** `architecture/domains/03-contracts/observation/visual_observation_contract.md`  
**Type:** Public cross-domain contract specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Contracts — Observation  
**Consumers:** Vision، Chart Engine، Market Data، Market Structure، Intelligence و Validation.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.

## 1. Single responsibility
تعریف مشاهده استخراج‌شده از فریم بصری با region، coordinate space، engine provenance، confidence semantics و uncertainty.

## 2. Explicit exclusions
گرفتن screenshot، اجرای OCR/vision یا استنتاج بازار.

## 3. Ownership and consumers
- Exclusive owner: Contracts — Observation.
- Allowed consumers: Vision، Chart Engine، Market Data، Market Structure، Intelligence و Validation..
- No consumer may import this owner's private implementation.

## 4. Allowed dependencies
EvidenceReference، ProvenanceReference، ChartSnapshot، stable IDs و time primitives.

## 5. Forbidden dependencies
وابستگی به engine-specific object، داده بازار خارجی، MT5 API/MQL5 bridge یا raw UI execution.

## 6. Inputs and outputs
ورودی: source evidence و observation payload. خروجی: VisualObservation typed و provenance-linked.

## 7. Contract schema and invariants
observation_id، evidence_id، region، coordinate convention، observed_at، engine/model/version، preprocessing lineage، value/type، confidence semantics و uncertainty.
- Field types, units, bounds, nullability, version and serialization semantics must be explicit.
- Contracts are immutable value boundaries; state mutation remains in the owning domain.

## 8. Errors and uncertainty
low-quality، occluded، conflicting، out-of-bounds یا unreadable input باید UNKNOWN/ABSTAIN بماند؛ OCR متن حقیقت قطعی نیست.
- Invalid, missing, stale or unverifiable data must not be coerced into success.
- FAIL, BLOCKED, OPEN and NOT PROVEN remain distinct.

## 9. Security and privacy
raw frame access scoped؛ PII/credentials redacted؛ image size/format bounded.
- Validate at trust boundaries, apply least privilege and redact secrets/PII.
- Bound payload size, nesting, resource use and access scope.

## 10. State ownership and concurrency
immutable observation؛ engine execution resources در Vision owner؛ concurrent batch output deterministic.
- Concurrency, transaction, cancellation and idempotency semantics must be explicit.
- No shared mutable state crosses domain boundaries.

## 11. Lifecycle and compatibility
- Stable contract ID and schema version are mandatory.
- Breaking changes require major version, consumer impact review, migration and deprecation window.
- Lifecycle completion and resource cleanup must be observable where applicable.

## 12. Requirement and CAP traceability
- Engineering Constitution §§8, 10, 12, 16, 25–29, 38–41 as applicable.
- Cross-cutting gates: G-LIFECYCLE, G-PRIVACY, G-PROVENANCE and G-TRACE.
- Primary CAP links: §§10, 16, 25, 30, 32, 40–41؛ CAP-VIS-001/CAP-CHART-001؛ G-PROVENANCE.

## 13. Required tests
schema validation، coordinate bounds، OCR ambiguity، confidence calibration claims، malformed images، provenance completeness و deterministic fixture tests.
Include schema, boundary, serialization, compatibility, negative-path, concurrency and fault-injection tests as applicable.

## 14. Acceptance evidence
original evidence hash، engine/version، preprocessing manifest، region map و corpus/test report.
Evidence must identify exact schema version/hash, producer/consumer versions, commit, build, environment, test layer, expected/actual result and verifier.

## 15. Release gates
- No ambiguous status, unbounded resource use, silent partial outcome or unverified claim.
- All mandatory consumers pass compatibility and negative-path tests.

## 16. Change control
- Owner review and consumer impact analysis are mandatory.
- Normative changes require ADR and synchronized traceability updates.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison
مقایسه با Pillow metadata discipline و Pydantic contracts؛ قبولی: every observation traceable and uncertainty-preserving.
Compare contract rigor with Pydantic/FastAPI, persistence boundaries with SQLAlchemy and runtime telemetry with OpenTelemetry as relevant. This is not a ranking claim; pass requires deterministic and independently reproducible tests.

## 18. Open decisions
- Exact serialization, persistence consistency, runtime budgets and retention values remain subject to approved ADR/measurement where not fixed by normative sources.
- Do not invent numeric thresholds.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
