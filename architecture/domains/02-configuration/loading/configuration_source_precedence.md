# CFG-003 — اولویت منابع تنظیمات

**File:** `architecture/domains/02-configuration/loading/configuration_source_precedence.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Loading  
**Consumers:** bootstrap و configuration audit/reporting.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف ترتیب قطعی و مستند منابع config، merge semantics، conflict detection و traceability مقدار نهایی تا منبع اصلی.

## 2. Explicit exclusions
تصمیم‌گیری پنهانی با precedence وابسته به ترتیب فایل‌ها یا تغییر policy در هر دامنه.

## 3. Ownership and consumers
- Exclusive owner: Configuration Loading.
- Allowed consumers: bootstrap و configuration audit/reporting.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
source descriptors، schema metadata و explicit precedence policy.

## 5. Forbidden dependencies and behaviors
precedence ضمنی، merge عمیق مبهم، duplicate key با نتیجه غیرقطعی و override امنیتی با منبع کم‌اعتماد.

## 6. Inputs and outputs
ورودی: مجموعه منابع و اولویت مصوب. خروجی: resolved values به‌همراه winning source و conflict report.

## 7. Owned contract boundary

This file owns deterministic source conflict and precedence semantics. No priority order is currently approved; conflicting eligible values fail closed until an ADR defines per-field source order and merge behavior. CFG-010 owns the field-to-source registry.

## 8. Error and uncertainty behavior
کم‌اعتمادترین منبع نباید safety/security controls را override کند؛ source values حساس redact شوند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
resolution deterministic و بدون mutable shared merge state؛ snapshot اتمیک.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

Precedence resolution is a pure operation over immutable, identified source snapshots and the pinned CFG-010 schema version. It owns no process-global state and must not mutate source documents. Identical source sets and schema versions produce identical values, conflicts and provenance regardless of enumeration order or concurrent caller scheduling. A resolver must reject a schema/registry version change during one resolution attempt.

## 11. Lifecycle and resources

Resolution creates no long-lived resource and does not publish configuration. It returns a complete resolved candidate or a typed conflict/failure for CFG-002/CFG-007 to handle. Temporary merge buffers are bounded by the schema/source limits; no source is re-read during resolution and no fallback source is consulted after a conflict.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 requires a single typed/validated schema, deterministic documented source handling, no secrets in sample config and immutable runtime configuration; §4 governs Python compatibility.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: lifecycle, cancellation, timeout, failure and cleanup at the actual loader/resource boundary.
- CAP-QUAL-001: reproducible build/CI and enforced architecture/quality gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. Do not invent one. CAP-INT-001/002 are interaction capabilities and are not direct Configuration CAPs.

## 13. Required file-specific tests

### Source precedence decision and acceptance contract

The current normative sources require one schema and deterministic, documented precedence (Engineering Constitution §27), but do not define the product's source classes or their priority order. Therefore no priority order is approved by this document.

**Binding interim rule**
- CFG-010 is the only owner of the field registry. Each field must declare its permitted source classes and merge policy there.
- A source not explicitly registered for a field is rejected.
- If two eligible sources provide semantically different values for a field and no approved precedence rule exists, resolution fails closed with a typed conflict; it MUST NOT select the last file, environment order, alphabetical order or process-dependent winner.
- Equal canonical values may be accepted only if the resolver records all contributing source identities and applies a deterministic canonicalization rule.
- Safety invariants and protected policy are never overridable by ordinary configuration precedence.
- Merge is prohibited by default. A field may opt into a merge strategy only when its schema defines ordering, duplicate handling, null/empty semantics and deterministic output.

**Required acceptance assertions**
1. Every field's allowed sources and precedence are present in the CFG-010 registry; zero unregistered source reads.
2. Test every approved source pair for absent, equal and conflicting values.
3. Repeated resolution of identical inputs produces byte-for-byte equivalent canonical output and identical provenance.
4. Reordering source enumeration does not change the result.
5. A lower-trust source cannot override a protected safety/security invariant.
6. Duplicate keys within one source document, canonicalization collisions, ambiguous merges and unsupported source classes produce typed failures, not silent precedence. Equal canonical values supplied by distinct eligible sources are handled by assertion 4 and may be accepted only with complete provenance.
7. A resolved manifest records schema version, source IDs/hashes, selected value provenance and conflict decisions without exposing secret values.

**Open decision:** exact source classes, trust tiers, priority order and any per-field merge strategy require an ADR.

## 14. Objective acceptance evidence

Acceptance is based on the exact assertions in §13, a reviewed ADR for every unresolved policy, test output bound to the exact commit/schema version, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Any unresolved mandatory input, resource bound or source policy leaves Acceptance = NOT PROVEN and Release = BLOCKED.

## 15. Release gates
- Invalid or ambiguous mandatory configuration must never silently become a usable default.
- All profile combinations preserve safety invariants.
- No secrets or unapproved environment values may leak.
- Missing target/platform compatibility evidence remains NOT PROVEN.

## 16. Dependency and change control
- Configuration keys are versioned; removals/renames require migration/deprecation policy.
- New source types or secret providers require dependency/security review and ADR.
- Do not modify main or merge a PR without explicit repository-owner approval.

## 17. Benchmark comparison (non-ranking)

Compare the relevant practices with Pydantic Settings (typed source parsing), Django (configuration lifecycle) and secure platform configuration patterns. This is a domain-specific review rubric, not a claim of equivalence or ranking. Acceptance is determined only by §13 and independent evidence.

## 18. Open decisions
- **Cross-domain identity and provenance contract blocker (03-contracts):** The owner branch `03-contracts` contains CTR-009 EvidenceReference, CTR-010 ProvenanceReference and CTR-011 StableIdentifier, but all three are explicitly NOT ACCEPTED and each records an OPEN/BLOCKING field-level schema finding under CTR-035 §5. CTR-010 references CTR-009 for artifact identity and stable typed identifiers governed by CTR-011; these are linked dependencies, not interchangeable local fields. The `02-configuration` branch snapshot still has the earlier zero-byte CTR-010 file because owner-branch changes have not been incorporated. CFG-003 requires identified immutable source snapshots and a resolved manifest containing source IDs/hashes and value provenance, but there is no accepted canonical schema for typed identity, artifact references, digest algorithm/scope, capture/version semantics or lineage. CFG-003 MUST NOT invent a competing source descriptor, identifier format or digest format. Deterministic resolution may be specified, but its source identity/provenance output contract remains NOT ACCEPTED until Contracts completes and approves CTR-009/010/011 (including their cross-contract mapping) and the approved versions are made available to this branch.

- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve config file format, schema versioning, exact path policy, reload policy and numeric resource bounds where not already normative.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
