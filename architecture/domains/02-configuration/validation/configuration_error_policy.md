# CFG-009 — سیاست خطاهای تنظیمات

**File:** `architecture/domains/02-configuration/validation/configuration_error_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Validation  
**Consumers:** bootstrap UI/CLI diagnostics و validation pipeline.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف taxonomy، aggregation، redaction و ارائهٔ خطاهای parse/schema/semantic/source/profile به شکل typed و قابل اصلاح.

## 2. Explicit exclusions
تصمیم‌گیری دامنه‌ای یا تبدیل خطای پیکربندی به مقدار پیش‌فرض بی‌صدا.

## 3. Ownership and consumers
- Exclusive owner: Configuration Validation.
- Allowed consumers: bootstrap UI/CLI diagnostics و validation pipeline.
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
schema validators و common error contract در 03-contracts.

## 5. Forbidden dependencies and behaviors
exception swallow، error string مبهم، افشای secret/path، جمع‌آوری ناقص خطاها یا تبدیل invalid به default.

## 6. Inputs and outputs
ورودی: parse/validation failures. خروجی: deterministic error collection با code، field path و remediation hint امن.

## 7. Owned contract boundary

This file owns configuration-specific error classification, aggregation and safe diagnostics. The canonical cross-domain error envelope is owned by 03-contracts; this document must conform to it rather than define a competing shared type.

## 8. Error and uncertainty behavior
redaction پیش‌فرض؛ عدم نمایش مقدار حساس یا مسیرهای private؛ log injection prevention.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
aggregation deterministic و thread-safe؛ diagnostics immutable پس از تولید.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency

Error classification is stateless and deterministic. Each validation attempt owns its bounded error collection; no mutable global "last error" or shared accumulator is allowed. Once emitted, the public error envelope is immutable. Concurrent failures retain their own operation/correlation identifiers; aggregation order is deterministic within one validation result and never depends on thread scheduling.

## 11. Lifecycle and resources

Error records are created only at a defined failure boundary and are passed to the approved diagnostic/observability consumer. Raw exceptions and source payloads remain within their protected owner boundary and are not retained indefinitely. Aggregation must stop at an owner-approved numeric maximum and emit an explicit truncation state. No numeric maximum is currently approved: this limit remains OPEN pending resource measurements and ADR approval. Until approval, an implementation must not select or imply a default ceiling, and this requirement remains NOT READY for implementation acceptance.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 defines the product configuration boundary; §4 defines Python compatibility policy.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001 covers actual resource lifecycle, cancellation, timeout and cleanup.
- CAP-QUAL-001 covers reproducible CI, security/quality checks and enforced architecture boundaries.
- CAP-VAL-001 covers independent, commit-bound acceptance.
- PH-01 contains no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities and are not direct configuration acceptance CAPs.

## 13. Required security/validation tests

### Typed error model and acceptance contract

Every configuration failure must be represented by a stable typed error record, not an unstructured string. The canonical cross-domain error envelope is owned by 03-contracts; CFG-009 owns configuration-specific classification and safe presentation. CFG-009 MUST map each public configuration failure to the immutable DomainError contract (CTR-004), not publish a competing record type.

**Current dependency gate:** The expected canonical source path `architecture/domains/03-contracts/errors/domain_error_taxonomy.md` exists on this branch but is an empty file (zero bytes). The 03-contracts directory index does not supply the missing schema. Therefore CTR-004's field definitions, enum members, requiredness, serialization rules and compatibility/versioning semantics are NOT AVAILABLE FOR VERIFICATION. The field list below records constraints already referenced by this specification; it is not evidence that the canonical contract has defined or approved them. CFG-009 MUST NOT be treated as implementable or accepted against an absent contract. The Contracts owner must complete and approve the canonical schema before configuration-specific mappings can be finalized.

**Required mapping to CTR-004**

- `error_id`: mandatory stable identifier for this individual error occurrence, as required by CTR-004. It is distinct from the reusable `error_code`.
- `error_code`: stable registered configuration code; consumers branch on this code, never on message text.
- `category`: use the CTR-004 category that reflects the failure (normally VALIDATION, CONFLICT, UNAVAILABLE, STALE, UNAUTHORIZED, TIMEOUT, CANCELLED, INTEGRITY or UNEXPECTED); do not add configuration-only values to the shared enum.
- `severity`, `operation_id`, optional `resource_id`, `correlation_id`, bounded `safe_message`, optional safe `cause_ref`, `retry_disposition`, `effect_state` where applicable, and timezone-aware UTC `occurred_at` follow CTR-004 semantics.
- `field_path` and configuration source identifiers are safe context only; source values, secret values, raw exception representations and private paths are excluded.
- Retry disposition is NEVER for deterministic invalid input; CONDITIONAL only for transient provider/OS failures when the owning operation has bounded retry, deadline and idempotency proof. It never authorizes retry by itself.
- Configuration validation failures have no external side effect by default; if a loader/provider operation may have partially acted, preserve effect_state PARTIAL or UNKNOWN rather than assuming NONE.

**Configuration-specific diagnostic attributes (not additional CTR-004 envelope fields)**

The following attributes refine configuration diagnostics; they do not extend or replace the public CTR-004 schema. They may be exposed only through CTR-004 fields whose semantics permit them (for example, a safe `field_path`, bounded/redacted safe context, or `cause_ref`). A dedicated serialized field, stable field-ID registry, or additional public enum must not be introduced by CFG-009. If an attribute cannot be represented without changing CTR-004 semantics, it remains OPEN pending a Contracts-owner decision and approved schema change.

- classification stage (source, path, decoding, parsing, precedence, schema, semantic validation, profile, secret resolution, resource limit or lifecycle);
- severity and recoverability;
- stable field ID when known, safe field path and source ID;
- expected type/constraint in non-sensitive form;
- remediation guidance that does not disclose secrets or private filesystem details;
- correlation ID and schema/profile version;
- redaction classification and originating cause category.

Raw input values, secret values, complete environment dumps, credential-bearing paths and arbitrary exception repr/tracebacks MUST NOT cross the diagnostic boundary. Preserve the underlying exception only in a protected internal diagnostic channel if the approved observability policy permits it.

**Aggregation behavior**
- Validation order and error ordering must be deterministic for identical inputs.
- Collect independent field errors only within an approved maximum error count; that numeric ceiling remains OPEN until workload/resource testing.
- If the error ceiling is reached, emit an explicit truncation marker and fail; never silently drop remaining errors.
- Infrastructure failure, cancellation and timeout are not reclassified as ordinary validation errors.
- No error is converted into a default or successful configuration result.

**Required acceptance assertions**
1. Each failure stage emits the expected stable code/classification and safe field/source identity.
2. Secret canaries and private-path canaries are absent from every public diagnostic surface.
3. Identical inputs produce identical ordered diagnostics.
4. Error aggregation at limit and limit+1 is bounded and explicitly reports truncation.
5. Cancellation and timeout remain distinguishable from invalid user input.
6. UI/CLI presentation preserves severity and remediation without changing the underlying error state.
7. No malformed diagnostic input causes log injection or unbounded output.

**Open decisions:** (1) the final error-code namespace; (2) an explicit, owner-approved failure-stage mapping from each applicable stage listed above to a registered `error_code`, CTR-004 `category`, `retry_disposition` and `effect_state` applicability; and (3) the maximum aggregated error count. The mapping must be checked against the completed CTR-004 field-level schema and approved by the Contracts and Configuration owners (with an ADR where required). Neither this document nor an implementation may infer missing codes or stage mappings. Until these decisions and the CTR-004 schema are approved, stage-to-code conformance remains OPEN / NOT PROVEN.

## 14. Objective acceptance evidence

Acceptance requires every assertion in §13, an approved decision for all OPEN items, conformance with the canonical 03-contracts envelope, test artifacts bound to the exact commit/schema version, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Until all mandatory evidence is present, Acceptance = NOT PROVEN and Release = BLOCKED.

## 15. Release gates
- Invalid, ambiguous or unauthorized configuration must not become silently usable.
- All profiles preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys and schemas are versioned; removals/renames require migration/deprecation policy.
- New source types, secret providers or reload mechanisms require security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison (non-ranking)

Compare only the relevant practices with Pydantic's typed validation/error behavior, Django's deployment/security configuration boundaries and established secret-management principles. This is a domain-specific review rubric, not an equivalence or ranking claim. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions
- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve exact config format, schema versioning, path policy, reload policy and resource bounds where normative sources leave them OPEN.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.


### Review status

**Specification:** Contract and failure behavior clarified; provider/namespace decisions remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This section supersedes earlier generic policy and acceptance wording in this file.
