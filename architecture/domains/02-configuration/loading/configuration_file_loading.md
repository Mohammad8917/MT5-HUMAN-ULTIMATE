# CFG-001 — بارگذاری فایل تنظیمات

**File:** `architecture/domains/02-configuration/loading/configuration_file_loading.md`  
**Document type:** Configuration architecture specification  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Configuration Loading  
**Consumers:** bootstrap/configuration composition و validation؛ دامنه‌ها فقط snapshot معتبر را مصرف می‌کنند.  
**Normative sources:** Engineering Constitution 2026; PH-01 CAP Matrix; approved ADRs.  
**Python policy:** ADR-PLAT-001 (04-platform) records the product minimum as Python 3.13; Python 3.12 is not supported. Later stable minor releases remain evaluation-only until the full compatibility matrix passes. Constitution §§4 and 19 have been harmonized with the ADR in `01-foundation`; configuration metadata/lock constraints and CI matrices still require alignment. Runtime compatibility is NOT PROVEN.

## 1. Single responsibility
خواندن فایل‌های تنظیمات از مسیرهای مصوب با اعمال سقف‌های عددیِ مصوب برای اندازه و منابع، کنترل encoding و نوع فایل و رفتار خطای قابل پیش‌بینی؛ بدون اجرای محتوا. تا زمان تصویب سقف‌ها، bounded بودن بارگذاری اثبات‌شده نیست و پذیرش آن مسدود است.

## 2. Explicit exclusions
تفسیر منطق دامنه، انتخاب ابزار MT5، تغییر تنظیمات سیستم‌عامل یا خواندن فایل از مسیر دلخواه کاربر بدون policy.

## 3. Ownership and consumers
- Exclusive owner: Configuration Loading.
- Allowed consumers: bootstrap/configuration composition و validation؛ دامنه‌ها فقط snapshot معتبر را مصرف می‌کنند.
- Consumers receive validated immutable configuration only; they cannot access raw source loaders.

## 4. Allowed dependencies
filesystem port مصوب، configuration schema، مسیرهای allowlisted و file metadata.

## 5. Forbidden dependencies and behaviors
path traversal، اجرای YAML/JSON، arbitrary file access، import کد از config، symlink escape و fallback پنهان.

## 6. Inputs and outputs
ورودی: مسیرهای مصوب و محدودیت خواندن. خروجی: raw configuration document با source metadata یا typed load error.

## 7. Owned contract boundary

File acquisition is limited to approved roots and registered parsers. This file owns file/path/parse behavior only; canonical field metadata belongs exclusively to CFG-010. Format, encoding, roots and numeric parser limits remain OPEN until approved.

## 8. Error and uncertainty behavior
مسیرها canonicalize و محدود شوند؛ محتوای فایل untrusted است؛ خطاها نباید مسیرهای حساس را افشا کنند.
- Errors are typed, actionable and redacted. Missing mandatory configuration blocks startup or the dependent capability.
- Preserve FAIL, BLOCKED, OPEN and NOT PROVEN as distinct states.

## 9. Security and privacy
خواندن فایل باید پس از تصویب سقف‌های عددی، bounded باشد؛ تا آن زمان bounded بودن عملیاتی اثبات‌شده نیست. تغییر هم‌زمان فایل باید با snapshot/atomic read مدیریت شود؛ handleها بسته شوند.
- No secrets in source control, logs, exception text, telemetry or diagnostic dumps.
- Apply least privilege, path restrictions, allowlists, bounded parsing and data minimization.

## 10. State ownership and concurrency

Each file-read operation owns its own file handle and parser instance. Its input buffer must be bounded by an approved byte budget; until that budget is approved, no bounded-buffer acceptance claim is permitted. No parser or mutable document object is shared between concurrent loads. The loader captures the opened-file identity and the exact byte snapshot used for parsing; a path change between validation and open must not redirect the read. A concurrent writer that invalidates the approved file identity/metadata causes a typed load failure; it must not produce a mixed or partially read document.

## 11. Lifecycle and resources

The loader opens resources only after root/path/type checks. It may claim bounded reading only after an explicit byte budget is approved; until then configuration loading remains NOT ACCEPTED. Once approved, it reads within that budget and closes the handle on success, parse failure, timeout and cancellation. No file watcher is owned here. Temporary buffers and parser state are operation-scoped and released before returning the raw parsed document or typed error. No partially parsed document is published.


## 12. Normative traceability and CAP mapping

- Engineering Constitution §27 requires a single typed/validated schema, deterministic documented source handling, no secrets in sample config and immutable runtime configuration; §4 governs Python compatibility.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: lifecycle, cancellation, timeout, failure and cleanup at the actual loader/resource boundary.
- CAP-QUAL-001: reproducible build/CI and enforced architecture/quality gates.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 defines no dedicated Configuration CAP. Do not invent one. CAP-INT-001/002 are interaction capabilities and are not direct Configuration CAPs.

## 13. Required file-specific tests

### File-loading decision and acceptance contract

**Approved behavior now**
- Treat every configuration file as untrusted data; parsing MUST NOT execute code, instantiate arbitrary objects, import modules or perform domain actions.
- A file is eligible only when its canonical resolved path is inside an explicitly approved configuration root and its format/parser is registered.
- Reject path traversal, path escape, unresolved/ambiguous paths, symlink/reparse-point escape, unsupported file type, malformed encoding, duplicate-key ambiguity within one parsed document, and parser errors. Repeated values for the same canonical field across distinct sources are governed by CFG-003, not by this parser-level rule. Do not silently fall back to another file.
- Open/read behavior must bind the validated path to the opened file handle to reduce time-of-check/time-of-use races; revalidate identity/metadata where the platform adapter permits.
- No implicit encoding or format guessing. Exact format, encoding and search roots remain OPEN until an ADR records the product choice.

**Resource limits — OPEN, not defaults**
The following limits must be set from representative configuration fixtures and target workload, then approved: maximum bytes per file, total bytes across sources, number of files, parser nesting depth, key count, scalar/string length, parse deadline and peak-memory budget. Until approved values exist, configuration loading is NOT ACCEPTED and must not be described as bounded.

**Required acceptance assertions**
1. A path outside every approved root is rejected; no bytes outside the root are read.
2. Traversal, symlink/reparse escape and path replacement races are rejected or detected.
3. Unsupported format/encoding, malformed document, duplicate ambiguous key and invalid root fail closed.
4. Every resource-limit boundary is tested at limit and limit+1; the test report records the approved limit and measured behavior.
5. A parser timeout/cancellation closes handles and leaves no partially published configuration.
6. A failed candidate never triggers an alternate-source fallback or partially usable snapshot.
7. Diagnostics identify source ID and safe error code but redact contents, credentials and sensitive paths.

**Unresolved decisions:** format, encoding, root list, file-selection rule and numeric resource ceilings. Do not invent these values.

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
- **Cross-domain provenance contract blocker (03-contracts):** The owner branch `03-contracts` now contains CTR-010, but it is explicitly NOT ACCEPTED and its field-level schema is OPEN under CTR-035 §5. Its dependent CTR-009 EvidenceReference is also NOT ACCEPTED and lacks the mandatory field-level schema. The `02-configuration` branch snapshot still has the earlier zero-byte CTR-010 file because the owner-branch changes have not been merged or otherwise incorporated. Therefore CFG-001 cannot yet rely on an accepted canonical definition for source identity, artifact locator, digest algorithm/scope, capture metadata, privacy/access controls or compatibility. CFG-001 MUST NOT create a competing local contract. File acquisition remains NOT ACCEPTED until Contracts completes and approves CTR-009/010 field schemas and their shared serialization/versioning decisions, and the approved contract version is made available to this branch.

- Align project metadata/lock constraints and CI matrices with ADR-PLAT-001; attach full compatibility evidence before claiming any later stable Python minor. Constitution harmonization is complete in `01-foundation`.
- Approve config file format, schema versioning, exact path policy, reload policy and numeric resource bounds where not already normative.
- Android remains architecture-reserved and disabled until a separately approved phase.

## 19. Status
**Specification:** Drafted for review.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED until all applicable mandatory gates PASS.
