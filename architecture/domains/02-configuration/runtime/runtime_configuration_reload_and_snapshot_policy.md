# CFG-007 — سیاست snapshot و بارگذاری مجدد تنظیمات

**File:** `architecture/domains/02-configuration/runtime/runtime_configuration_reload_and_snapshot_policy.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Runtime  
**Consumers:** composition root و تمام مصرف‌کنندگان snapshot.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
تعریف قواعد immutable snapshot، generation، atomic publication، سازگاری مصرف‌کنندگان و محدودیت reload در زمان اجرا.

## 2. Explicit exclusions
پیاده‌سازی watcher عمومی، تغییر state دامنه یا reload خودکار بدون تأیید سیاست.

## 3. Ownership and consumers
- Exclusive owner: Configuration Runtime.
- Allowed consumers: composition root و تمام مصرف‌کنندگان snapshot.
- Consumers receive only validated immutable configuration or the specific reference/diagnostic contract owned here.

## 4. Allowed dependencies
configuration lifecycle contract، validated config و lifecycle coordinator.

## 5. Forbidden dependencies and behaviors
mutate-in-place، reload جزئی غیراتمی، mixed-generation reads، publish پیش از validation و reload برای safety controls.

## 6. Inputs and outputs
ورودی: validated candidate config و current generation. خروجی: published immutable snapshot یا rejection با علت.

## 7. Owned contract boundary

This file owns immutable configuration generations, atomic publication and reload policy. Reload is DISABLED by default; enabling it requires a reviewed ADR and target-level conformance evidence. CFG-002 owns startup lifecycle orchestration.

## 8. Error and uncertainty behavior
مقادیر حساس در diff و snapshot diagnostics redact شوند؛ reload باید policy safety را حفظ کند.
- Errors are typed, deterministic and redacted. Missing mandatory configuration blocks dependent startup/use.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
publish اتمیک؛ readers pin به generation؛ concurrent reload serialize یا reject؛ cancellation و shutdown watcher deterministic.
- Apply least privilege, data minimization, safe diagnostics and dependency provenance.
- Never place secret material in source control, configuration snapshots, logs or test artifacts.

## 10. State ownership and concurrency

CFG-007 owns the generation counter, atomic publication boundary and reader-lease semantics. A candidate is immutable after validation begins. Publication is one atomic swap with one documented linearization/commit point; readers pin exactly one generation for the lifetime of their declared operation. Cancellation racing with publication is arbitrated at that commit point: if cancellation is accepted before commit, the candidate is rejected and the current generation remains unchanged; if commit has completed, publication stands and cancellation cannot retroactively unpublish or roll back the committed generation. The publication primitive must expose an unambiguous committed/not-committed outcome to CFG-002; an indeterminate outcome is a typed failure requiring reconciliation against the authoritative current generation before any retry or shutdown decision. Concurrent candidates are serialized or rejected under one deterministic policy; last-writer-wins and mixed-generation reads are forbidden. Generation and lease state must be bounded by an approved resource budget.

## 11. Lifecycle and resources

A newly published generation does not immediately destroy the prior generation. Retirement waits for all valid reader leases to close, then releases generation-owned references and resources deterministically. Lease expiry, forced shutdown, maximum retained generations and rollback behavior remain OPEN until an ADR defines measurable bounds. With reload disabled, no watcher, polling task or reload queue may be created.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §4 (Python compatibility) and §27 (configuration schema, immutable runtime config, reload and operational lifecycle).
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: resource lifecycle, cancellation, timeout, recovery and cleanup.
- CAP-QUAL-001: reproducible compatibility/CI and enforced architecture gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. CAP-INT-001/002 are interaction capabilities, not direct configuration acceptance CAPs.

## 13. Required profile/lifecycle acceptance tests

### Snapshot publication and reload acceptance contract

**Default policy: runtime reload is DISABLED.** This follows Engineering Constitution §27: runtime configuration is immutable and reload is permitted only with a designed lifecycle. No watcher or implicit hot reload is authorized by this specification.

**Snapshot lifecycle**
1. Read candidate sources under the approved CFG-001/003/004 policies.
2. Parse and validate the entire candidate against one pinned CFG-010 schema version.
3. Resolve the profile and validate/bind opaque secret references under CFG-008 without retrieving secret material. Actual secret material is resolved only at the authorized use boundary; it is never copied into the candidate or published snapshot. A startup-critical secret dependency, if any, requires an explicit owner-approved classification and must not be inferred from reference validation.
4. Verify all safety invariants and consumer compatibility.
5. Construct a new immutable snapshot with monotonically increasing generation, schema/profile versions, creation timestamp and source provenance.
6. Publish atomically at one composition-root boundary.
7. New consumers pin the new generation; existing consumers retain their original immutable generation until their declared operation/lease ends.
8. Retire the old generation only after all permitted readers release it.
9. Any failure before publication leaves the current generation unchanged and records a redacted typed failure.

**Reload remains prohibited** for safety-critical fields, platform identity, authorization policy and any field whose consumer compatibility/transition semantics are not explicitly approved. No reload is enabled merely because a file watcher detects a change.

**Open decisions**
- Whether reload is ever enabled in production.
- Consumer lease/maximum retention semantics and generation exhaustion behavior.
- Whether rollback to last-known-good is allowed, and how secret rotation/revocation interacts with pinned generations.
- Atomic publication primitive per supported runtime and its cancellation/shutdown behavior.
- Numeric reload deadline, memory ceiling and maximum retained generations; these require workload measurements and ADR approval.

**Required acceptance assertions**
1. With reload disabled, source changes have no effect until controlled restart.
2. Candidate validation failure leaves the current generation and all readers unchanged.
3. Concurrent readers observe exactly one complete generation; mixed-generation reads are impossible.
4. Concurrent reload requests are serialized or rejected deterministically; no lost update or unbounded queue.
5. Cancellation before the atomic publication commit point releases candidate-owned resources and leaves the current generation unchanged; cancellation racing with commit follows the deterministic arbitration in §10. After commit, cancellation never retroactively removes the published generation. No partial candidate is published.
6. Old snapshots are not retired while an authorized reader still holds a lease; all leases eventually release under the approved bounded policy.
7. Secret revocation/rotation and rollback tests prove no stale credential is silently reused.
8. Fault injection around validation, publication and retirement leaves a recoverable, auditable state.

A successful unit test of an in-memory fake is insufficient for atomicity claims; adapter/runtime conformance evidence is required.

## 14. Objective acceptance evidence

Acceptance requires the exact assertions in §13, a reviewed decision for every OPEN item, target/runtime compatibility evidence where applicable, and independent validation under CAP-VAL-001. A benchmark reference or prose-only claim is insufficient. Until all mandatory evidence is present, Acceptance = NOT PROVEN and Release = BLOCKED.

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

Compare the relevant practices with CPython's platform/version support discipline, Django's deployment configuration boundaries and Pydantic's typed immutable settings patterns. This is a domain-specific review rubric, not an equivalence or ranking claim. Acceptance is determined only by §13 and independent evidence.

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

**Specification:** Policy boundaries clarified; target-specific compatibility and unresolved decisions remain OPEN.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Supersession:** This section supersedes earlier generic policy and acceptance wording in this file.
