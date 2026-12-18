# Platform

**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: مرزهای سازگاری سیستم‌عامل و قابلیت‌های پلتفرم؛ Windows هدف فعلی و Android صرفاً آینده. ممنوع: منطق تحلیل بازار.

## Dependency rule

This domain communicates through approved contracts. It must not import another domain's internal implementation or create circular dependencies.

## Traceability

Requirements and acceptance coverage must be linked to the three normative documents before implementation is authorized. This directory does not assert that any capability is implemented or accepted.


**Status:** Architecture ownership boundary only — NOT IMPLEMENTED.

مسئولیت: مرزهای سازگاری سیستم‌عامل و قابلیت‌های پلتفرم؛ Windows هدف فعلی و Android صرفاً آینده. ممنوع: منطق تحلیل بازار.

## Domain ownership
This domain owns platform capability declarations, compatibility policy, Windows-specific adapters, runtime/resource policies, and platform test-environment contracts. It does not own application workflows, market interpretation, MT5 business semantics, safety authorization policy, persistence schema, or presentation.

Each file has one authoritative responsibility. Windows-specific code is isolated behind platform-neutral contracts; portable policy must not import Windows APIs. Composition-root wiring is outside adapter ownership.

## Required invariants
- Current product target: Windows desktop with a visible MT5 UI. Android is future-only and not enabled, packaged, or runtime-supported in this phase.
- No MT5 Python API, MQL5 bridge, external market-data feed, order-entry route, or hidden terminal interface.
- Unknown OS/runtime capability, process identity, resource state, or adapter result fails closed.
- Platform APIs are accessed only through narrow adapters and explicit typed contracts.
- All owned resources have one owner, bounded lifetime, cancellation/timeout behavior, and deterministic cleanup.
- Concurrency safety is explicit; no assumption is made that the GIL or built-in containers provide application-level thread safety.
- Compatibility claims require reproducible evidence for the exact OS, Python, dependency, architecture, and build tuple.

## Dependency policy
Allowed: 03-contracts public contracts; standard-library APIs within the approved Python baseline; narrowly scoped platform libraries behind adapters; approved configuration values passed by the composition root.
Forbidden: importing internals from other domains; upward dependencies on 16-application or 17-presentation; market-data/network clients; MT5 APIs/MQL5; global mutable configuration; hidden service locators; platform-specific imports in portable policy modules.

## Normative traceability
Engineering Constitution 2026: §§4, 5, 6, 8, 9, 10, 19, 22–24, 26–30, 36–40. PH-01 capability matrix: CAP-OBS-001, CAP-OBS-002, CAP-INT-001, CAP-INT-002, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 where applicable. These links indicate contribution/evidence, not sole ownership or acceptance. The 41-section constitution remains normative; this README is not a substitute for its full traceability matrix.

## Validation and release gate
Require architecture dependency tests, OS adapter contract tests, failure-injection tests, bounded-resource and shutdown tests, security tests for process/path/input boundaries, and real Windows integration evidence. CI green on a non-Windows runner does not prove Windows compatibility. Missing evidence is NOT PROVEN, never PASS.

## Benchmark method
Review platform boundaries and lifecycle design against relevant practices in CPython, uv, pytest, Pillow, and OpenTelemetry Python. Compare only applicable concerns—runtime compatibility, packaging, testing, image/resource handling, telemetry and lifecycle. This is a review rubric, not a ranking or claim of parity.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. **Architecture review:** SPECIFICATION DRAFT; cross-domain dependency and requirement-ID audit remains required. Release remains BLOCKED until all applicable mandatory gates pass.
