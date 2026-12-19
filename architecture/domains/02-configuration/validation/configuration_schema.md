# CFG-010 — قرارداد schema تنظیمات

**File:** `architecture/domains/02-configuration/validation/configuration_schema.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Validation  
**Consumers:** file/env loaders، profile resolver و application composition.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف schema versioned و typed برای تنظیمات محصول، constraints، defaults، sensitivity، mutability و migration policy.

## 2. Explicit exclusions
نگهداری runtime config state یا تفسیر semantics دامنه‌های بازار/تعامل.

## 3. Ownership and consumers
- Exclusive owner: Configuration Validation.
- Allowed consumers: file/env loaders، profile resolver و application composition.
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
schema primitives و common types از 03-contracts؛ field ownership در Configuration.

## 5. Forbidden dependencies and behaviors
untyped dict انتشار‌یافته به دامنه‌ها، implicit coercion، default بدون rationale، unknown field acceptance ناخواسته.

## 6. Inputs and outputs
ورودی: raw values و schema version. خروجی: typed validated immutable configuration model یا structured validation errors.

## 7. Canonical schema contract

CFG-010 is the sole owner of the canonical configuration-field registry. The other CFG documents define source, loading, profile, secret and lifecycle rules; they MUST NOT invent or independently redefine product field names, defaults or bounds.

Every registered field MUST have one complete row containing:
- stable field ID and canonical key name;
- owning domain and accountable owner;
- purpose and data classification;
- exact type and serialization form;
- required/optional status;
- default, or an explicit statement that no default exists;
- inclusive/exclusive lower and upper bounds, enum members, units and precision where applicable;
- allowed source classes and the approved per-field precedence/merge decision or an explicit no-override/no-merge disposition, registered in CFG-010; CFG-003 owns the deterministic resolution and conflict semantics and does not create per-field permissions;
- environment-variable mapping, if approved, canonically registered in CFG-010 and enforced by CFG-004;
- sensitivity and redaction rule;
- mutability and lifecycle (startup-only or reloadable);
- platform/profile applicability;
- schema version, introduction/deprecation/removal version and migration rule;
- validation/error code and the tests/evidence that prove the field contract.

A field is NOT APPROVED if any required column is blank, described only in prose, marked TBD/OPEN, or inferred from an implementation detail. Unknown fields MUST follow CFG-011. The registry must be machine-checkable before implementation is authorized.

No product-specific configuration key inventory is established by the current normative documents. Therefore this specification intentionally does not fabricate field names, defaults, ranges or enum values. The field registry remains OPEN and this document remains NOT ACCEPTED until the owner approves the complete inventory.

## 8. Error and uncertainty behavior
secret fields فقط opaque refs؛ sensitive fields redacted؛ bounds برای جلوگیری از resource exhaustion.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
schema immutable per version؛ migrations pure/deterministic و بدون side effects.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency

The schema registry is immutable and versioned. One validation operation pins exactly one schema version from input capture through result creation; registry promotion cannot alter an in-flight validation. Validators are pure with respect to the input model and do not mutate caller-owned mappings. Concurrent validations against the same schema version produce equivalent typed results and deterministic diagnostics.

## 11. Lifecycle and resources

Schema versions are loaded/registered at controlled application initialization and retained while referenced by active configuration generations. A schema version cannot be removed while a published snapshot or supported migration path depends on it. Registry size, validation depth, input bytes and error count MUST be bounded by workload-derived limits approved before implementation acceptance. Those numeric limits are currently OPEN (see §18); until approved and evidenced, these operations are not proven bounded and CFG-010 remains NOT ACCEPTED. Unbounded schema/plugin discovery is prohibited.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §4 (Python compatibility policy) and §27 (configuration, secrets, immutable runtime configuration and reload lifecycle).
- PH-01 CAP Matrix §2: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE apply where relevant.
- CAP-OPS-001 applies to configuration startup, cancellation, timeout, reload and resource cleanup at the actual resource boundary.
- CAP-QUAL-001 applies to reproducible schema/build/CI and architecture enforcement evidence.
- CAP-VAL-001 applies to independent, commit-bound acceptance evidence.
- The current PH-01 matrix defines no dedicated Configuration CAP. Do not invent one or claim that a general CAP link proves configuration acceptance.
- CAP-INT-001 and CAP-INT-002 are MT5 interaction authorization/post-action verification capabilities; they are not direct Configuration CAPs and MUST NOT be used as generic configuration traceability.

## 13. Required contract and acceptance tests

The following tests are mandatory once an implementation exists; they are not claimed as executed by this specification:
1. Registry completeness: fail if any field lacks any mandatory metadata column; expected result is zero incomplete registered fields.
2. Registry uniqueness: fail on duplicate field ID, canonical key, environment mapping or conflicting owner.
3. Type/bounds: for every field, test valid minimum/maximum, just-outside bounds, wrong type, malformed serialization and precision/unit edge cases.
4. Default semantics: test absent, explicit null, empty string and explicit default as distinct cases wherever the field contract distinguishes them.
5. Precedence: test every approved source pair, equal-value duplicate, conflicting value and forbidden override; output must be deterministic and include winning-source provenance.
6. Immutability: mutation attempts against a published model/snapshot must fail or be impossible; an existing reader must never observe a partially updated generation.
7. Safety invariants: every profile/source combination must preserve SAFE-001..SAFE-007; configuration cannot expose an override that enables order execution or removes mandatory human confirmation.
8. Compatibility: test current schema and every explicitly supported migration path; unsupported future schema versions fail closed.
9. Security: prove secrets are reference-only, redacted in all diagnostics/artifacts, and inaccessible to unauthorized callers.
10. Property/fuzz tests: malformed keys, nested payloads, oversized inputs and adversarial values must not crash, hang, allocate without bounds or silently coerce.
11. Architecture: enforce that consumers depend only on the approved immutable configuration contract and do not read raw environment/files or import loader internals.
12. Test integrity: skipped, xfailed, disabled or weakened mandatory tests do not count as PASS.

## 14. Objective acceptance evidence

Acceptance requires all of the following evidence bound to one exact commit:
- a complete, reviewed field registry with zero missing mandatory columns and zero duplicate IDs/keys;
- approved schema version and compatibility/migration policy;
- approved source precedence, environment allowlist, path policy, resource limits, secret-provider contract, profile matrix and reload policy, each with its owning ADR or normative decision;
- generated schema/registry validation report and positive, negative, boundary, property/fuzz and contract-test reports;
- proof that all applicable safety invariants remain non-overridable;
- architecture dependency report showing no prohibited source access or dependency cycle;
- independent review and a traceable PASS/FAIL/BLOCKED result under CAP-VAL-001.
A prose statement, benchmark comparison, file count or existence of a test file is not acceptance evidence. Until every item above is present and independently verified, Acceptance = NOT PROVEN and Release = BLOCKED.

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

Use Pydantic for typed validation and explicit field constraints, Django for configuration boundary and deployment discipline, and CPython/packaging guidance for interpreter compatibility. Compare only the practices relevant to this schema contract: determinism, explicit defaults, validation errors, compatibility, security and reproducibility. This is a review rubric, not a claim of equivalence, superiority or global ranking. Acceptance is determined only by the objective assertions in §14 and independent evidence.

## 18. Open decisions and blockers

The following decisions are intentionally unresolved; no values may be invented to make this document appear complete:
- Full product-specific configuration key inventory and exact field metadata.
- Source precedence and merge semantics (CFG-003).
- Environment-variable allowlist, namespace and mapping (CFG-004).
- Supported configuration file formats, canonical search roots, symlink/path policy and parser limits (CFG-001).
- Numeric resource ceilings: file bytes, parser depth, key count, value length, source count, total snapshot size, load deadline and maximum aggregated errors. Each requires target/workload rationale and an approved decision.
- Field-level validation/error-code references: CFG-009 owns configuration error classification and mapping to CTR-004; CFG-010 may register only approved references and must not invent error codes. The CTR-004 schema is currently unavailable (the canonical taxonomy file is empty), and CFG-009's error-code namespace and failure-stage mapping remain OPEN; therefore this mandatory registry column cannot yet be completed or accepted.
- Approved secret provider(s), caller authorization, retrieval timeout/expiry and rotation behavior (CFG-008).
- Exact supported OS/runtime capability matrix (CFG-005/006).
- Reload enablement, rollback/last-known-good behavior and consumer lease compatibility (CFG-007).
- ADR-PLAT-001 records minimum Python 3.13; Python 3.12 is unsupported; later stable minors require full matrix evidence. Constitution §§4 and 19 are harmonized in `01-foundation`; metadata/lock/CI alignment and runtime proof remain required.
- Android remains future-reserved and disabled; it is not part of the current runtime support matrix.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.


## 20. Non-configurable safety invariants

The following product safety invariants are not ordinary configuration fields and MUST NOT be overridable by files, environment variables, profiles, CLI options, remote inputs or reload:

| Invariant | Required value/behavior | Configuration treatment |
|---|---|---|
| Automated order execution | `automated_order_execution = false` | Not user-configurable; enforced by the Safety/Interaction boundary. |
| Human confirmation | `human_confirmation_required = true` | Not user-configurable or suppressible by profile/source precedence. |
| Prohibited order actions | Buy, sell, close, modify, new order and one-click actions remain denied | No configuration key or alias may enable them. |

A configuration validation PASS does not itself prove the runtime safety gate. PH-01 G-SAFE and the relevant interaction acceptance tests must independently prove these invariants across all paths.

## 21. Review status

**Specification:** Corrected schema contract; field inventory and policy decisions remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This addendum is authoritative over any earlier generic field, CAP or acceptance wording in this file.


## 22. Requirement-derived inventory audit (evidence-bound)
This section records only configuration requirements traceable to current normative sources. It does not approve a field or invent a key name.

| Source | Evidence-backed requirement | Configuration-schema consequence | Status |
|---|---|---|---|
| Engineering Constitution 2026 §27, lines 793–795 | One typed/validated schema; deterministic documented source precedence; secrets excluded from sample config; immutable runtime config; reload only with an explicit design/lifecycle | CFG-010 owns the single typed registry; CFG-003/007/008 must supply approved source, reload and secret contracts | Required; detailed policies remain OPEN |
| Engineering Constitution 2026 §27, line 802 | Retention and deletion must be configurable and auditable | A retention/deletion policy input is required, but the source does not define a canonical key, type, unit, default, bounds or reload semantics | Requirement confirmed; field NOT APPROVED |
| APP-REQ-027 (16-application, Section 27) | Retention/deletion is configurable, enforced and auditable; application coordinates operations while resource-owning domains retain implementation ownership | Do not assign operational enforcement to Configuration; require an explicit policy contract and owner mapping | Requirement confirmed; decomposition incomplete |
| PERSIST-REQ-025 (15-persistence, Section 25) | Retention/deletion follows 14-safety; persistence stores/retrieves validated records; retention/performance thresholds remain OPEN | Policy semantics belong to 14-safety; persistence enforces storage/deletion behavior; Configuration may represent only an approved policy contract | Ownership boundary identified; field details OPEN |
| SAFE-REQ-007 (14-safety, Section 07) | Secret isolation, redaction, least privilege and non-overridable safety invariants | Secret material is never a configuration value; only approved opaque references may be represented. Safety invariants are not schema fields | Mandatory constraint |
| APP-REQ-017 (16-application, Section 17) | No trading/order execution, no external data, and final human authority | automated_order_execution=false, human_confirmation_required=true and denied order actions remain non-configurable invariants | Mandatory constraint |

### 22.1 Candidate disposition — retention/deletion policy

The normative sources prove that retention/deletion behavior must be configurable, enforced and auditable. They do not prove any exact configuration key or its type, unit, default, numeric limits, source mapping, mutability, platform applicability or migration behavior. Therefore:
- Do not create a guessed key such as retention_days, retention_policy or delete_after_days.
- 14-safety owns the retention/privacy policy; 15-persistence owns storage enforcement; 02-configuration may register the typed representation only after those owners approve a shared contract.
- No default, duration, exemption, deletion hold or reload behavior is approved by the cited requirements.
- The field remains OPEN / NOT APPROVED until a cross-domain decision supplies every mandatory registry column and tests.

### 22.2 Confirmed non-fields

- Secret values, credentials and tokens are never schema fields. An opaque secret reference is allowed only after CFG-008/provider authorization is approved.
- Product safety invariants are not user-configurable fields and cannot be overridden by file, environment, profile, CLI, remote input or reload.
- Python support policy is platform/build metadata, not a runtime product configuration field. ADR-PLAT-001 records Python >=3.13 and Constitution harmonization is complete; CI/metadata alignment and runtime compatibility evidence remain release blockers.
- No current normative source authorizes a general plugin/extension registry or arbitrary dynamic configuration keys.

### 22.3 Cross-domain source review

- The previously identified stale Python-policy statements in FND-024 (Section 22) and FND-029 (Section 39), including the stray `undefined` token in FND-024, were corrected in the owning `01-foundation` branch against approved ADR-PLAT-001.
- These corrections settle the policy decision and its traceability wording only. They do not prove runtime compatibility or close the exact Python/OS/architecture/dependency matrix, CI alignment or metadata evidence requirements.
- CFG-010 does not own or redefine Foundation requirements; future cross-domain findings must be corrected by their owning domain.

**Audit disposition:** one requirement-derived policy class (retention/deletion) identified, zero exact product configuration keys approved. CFG-010 correctly remains NOT ACCEPTED; a complete registry cannot be fabricated from the current source set.


## 23. Cross-domain retention contract gap (owner decision required)

Review of the owner-branch sources confirms that retention/deletion is a real requirement, but the semantic policy and storage-enforcement boundary is not yet contractually closed.

| Source | What it explicitly owns or requires | Missing or conflicting point |
|---|---|---|
| SAFE-PRIV-001 (14-safety, privacy/evidence_retention_privacy_policy.md) | 14-safety owns purpose limitation, access, retention/privacy constraints and requires evidence to be kept only for an approved purpose and period | It does not define the record-class taxonomy, approved periods, legal-hold authority, review cadence or deletion disposition for each class |
| PERSIST-RET-001 (15-persistence, retention/data_retention_and_deletion_policy.md) | 15-persistence claims ownership of record-class retention, deletion eligibility, legal/approved holds and deletion evidence; it also states that retention/deletion follows 14-safety | This overlaps with the Safety-owned policy boundary. No approved cross-domain contract defines who decides periods/holds versus who enforces them |
| PERSIST-OPS-003 (15-persistence, operations/diagnostic_retention_and_purge_policy.md) | Persistence owns bounded diagnostic purge mechanics, auditability, immutable records, hold protection and storage failure behavior | No approved diagnostic record classes, retention periods, purge trigger semantics or hold-release authority are supplied |
| SAFE-OPS-002 (14-safety, operations/diagnostic_export_authorization_and_data_minimization.md) | 14-safety owns export authorization, minimization, redaction and privacy constraints | It requires explicit retention/deletion policy but does not define the record schedule or persistence execution contract |
| PH-01 CAP-DATA-001 and Constitution §27 | Data governance and configurable/auditable retention are required; target thresholds remain OPEN | Neither source supplies product-specific periods, a field schema or a complete decision authority matrix |

### 23.1 Proposed ownership split — NOT YET APPROVED

- 14-safety should own policy semantics: purpose, data classification constraints, allowed retention rationale/period approval, legal or privacy holds, review requirements, and authorization to dispose or export.
- 15-persistence should own enforcement mechanics: durable record-class metadata, retention eligibility evaluation against the approved policy contract, hold-state enforcement, purge execution, referential-integrity handling, deletion verification and audit evidence.
- 02-configuration may expose only the approved policy inputs after 14-safety and 15-persistence approve one versioned shared contract. Configuration must not decide legal purpose, invent retention periods or override a hold.
- 16-application may coordinate lifecycle and operational reporting but must not become the policy authority or directly delete records.

This split is a proposed resolution for owner review, not an accepted architecture decision. Until an ADR or signed owner decision establishes it, the ownership conflict remains OPEN and blocks registration of any retention/deletion configuration field.

### 23.2 Required cross-domain decision record

The owners must jointly approve a versioned contract that defines, at minimum:
- record-class identity and accountable semantic owner;
- data classification, purpose and permitted processing;
- who approves the retention rationale and period, including jurisdiction-specific legal review where applicable;
- period representation, start event, expiry calculation, review cadence and early-disposal rules;
- hold types, authority to place/release a hold, precedence over expiry and auditable reason;
- disposal action per class (delete, anonymize, aggregate, archive or retain under an approved exception);
- treatment of immutable evidence, superseding records, linked blobs, backups, replicas and exports;
- partial-failure, retry, idempotency, verification and audit-evidence semantics;
- configuration mutability/reload behavior, migration/versioning and safe default when policy is missing or contradictory;
- positive, negative, boundary, hold, recovery, privacy and real-backend acceptance tests.

No numeric period, record class, configuration key, default, deletion algorithm or legal-hold rule is approved by the currently inspected documents.

**Audit disposition:** cross-domain retention requirement confirmed; policy/enforcement ownership contract OPEN; zero retention configuration fields approved. CFG-010 remains NOT ACCEPTED and Release remains BLOCKED.
