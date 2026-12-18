# FND-010 — سیاست Fail-Closed

**File:** `architecture/domains/01-foundation/principles/fail_closed_policy.md`  
**Document type:** Architecture specification / requirement traceability  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Owner:** Foundation Principles  
**Review state:** Initial specification; independent review required  
**Normative baseline:** Engineering Constitution 2026 at `eb1e3293dbaf4b798f6ea140be87ecb2c29cdb0b`; PH-01 CAP Matrix; Advanced Market Structure and MTF Acceptance Standard.  
**Python policy:** The conflict between Constitution §§4 and 19 and the requested Python >=3.13 baseline remains OPEN pending an approved ADR.

## 1. Single responsibility

تعریف توقف امن در نبود هویت، شواهد تازه، مجوز، ownership، قرارداد معتبر یا نتیجه قابل‌تأیید.

## 2. Explicit non-responsibilities

پیاده‌سازی authorization، تصمیم معاملاتی یا مکانیزم توقف UI.

## 3. Ownership and consumers

- **Exclusive owner:** Foundation Principles.
- **Allowed consumers:** تمام domain/application/interaction/safety و validation.
- Consumers may rely only on this file's published policy/contract; they must not modify its owned decisions indirectly.

## 4. Allowed dependencies

typed errors, status enums و safety contracts مصوب.

## 5. Forbidden dependencies and behaviors

fallback permissive، retry نامحدود، unknown-as-true، auto-confirm یا ادامه پس از postcondition نامعلوم.

## 6. Inputs and outputs

ورودی: prerequisite states. خروجی: explicit allow/deny/abstain/unknown و reason code.

## 7. Contracts and invariants

قرارداد نتیجه باید failure class، retryability، dependency state و correlation ID را حمل کند.

- Contract changes require versioning, compatibility analysis and review.
- No implicit defaults may weaken a mandatory safety or acceptance rule.

## 8. Errors, uncertainty and failure behavior

order/account actions مطلقاً ممنوع؛ human confirmation برای تعامل حساس؛ unknown مالکیت غیرقابل تغییر.

- Preserve the distinction between FAIL, BLOCKED, OPEN, NOT PROVEN, NOT APPLICABLE and DEFERRED.
- Missing evidence is NOT PROVEN; unavailable prerequisites are BLOCKED; incomplete acceptance definitions are OPEN.

## 9. Security and privacy

timeout/cancellation باید بدون orphan task و با cleanup قطعی تمام شود.

- Apply least privilege, input validation, safe logging, dependency provenance and data minimization.
- Security exceptions require a documented, scoped, time-limited ADR and cannot waive product safety invariants.

## 10. State ownership and concurrency

§§1, 2, 10, 24, 26, 30, 35, 40, 41؛ G-SAFE/G-IDENTITY/G-FRESHNESS/G-AUTH/G-OWNERSHIP/G-VERIFY

- No shared mutable state across domain boundaries.
- Define synchronization, cancellation, timeout and shutdown semantics wherever resources or concurrent tasks exist.

## 11. Lifecycle and resource management

- This specification owns only the lifecycle policy stated in its responsibility; concrete runtime resources belong to their owning domain/adapter.
- Initialization must be explicit; cleanup must be deterministic, idempotent and observable.
- No unbounded queue, background task or retry loop is permitted.

## 12. Requirement traceability

CAP-INT-001, CAP-INT-002, CAP-DRAW-001, CAP-OPS-001

## 13. Capability traceability

fault injection، permission denial، stale identity/evidence، ambiguous ownership، timeout، cancellation و post-action UNKNOWN tests.

These are traceability links, not acceptance claims. A CAP is accepted only when every mandatory assertion has PASS evidence at the required test layer.

## 14. Required verification

negative evidence و denial logs با commit/build/environment؛ هیچ test bypass مجاز نیست.

Tests must exercise externally observable behavior and meaningful invariants. Tests must fail if silently skipped, xfailed, disabled or filtered out. Mocks prove only consumer behavior, never real OS/MT5 runtime behavior.

## 15. Acceptance evidence

fail-closed policy سراسری است و domainها می‌توانند سخت‌گیرانه‌تر باشند نه permissive‌تر.

Every evidence record must identify requirement/CAP, exact commit, build, configuration, dependency lock, environment, fixture/source identity, procedure, expected/actual result, artifact hash, timestamp and verifier.

## 16. Failure and release gates

- Any violation of a mandatory safety invariant blocks release.
- Any unresolved ownership, dependency, contract or traceability ambiguity remains OPEN/NOT PROVEN.
- No aggregate score or completion percentage can override a failed mandatory gate.

## 17. Change control

- Changes to this file require a scoped PR and review by the owner.
- Normative changes require an ADR and synchronized updates to affected traceability documents and tests.
- Do not modify `main` or merge a PR without explicit repository-owner approval.

## 18. Benchmark and professional quality bar

undefined

Benchmarking is domain-specific and evidence-based. These references are comparison baselines, not a claim of ranking or equivalence. Acceptance requires measurable controls, reproducible tests and independent review.

## 19. Open decisions

- Resolve Python minimum/supported-version policy through one approved ADR and CI matrix.
- Confirm exact tool versions, quality thresholds and evidence retention values where the normative sources leave them OPEN.
- Any additional open item must have an ID, owner, impact and decision condition.

## 20. Final status

**Specification status:** Drafted for review.  
**Implementation status:** NOT IMPLEMENTED.  
**Acceptance status:** NOT PROVEN.  
**Release status:** BLOCKED until all applicable mandatory gates pass.
