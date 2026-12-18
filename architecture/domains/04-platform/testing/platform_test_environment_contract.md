# Platform Test Environment Contract

**Specification ID:** PLAT-TEST-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define reproducible test-environment declarations and evidence requirements for platform-dependent tests.

## Non-responsibilities
Does not own product test cases, business fixtures, CI workflow implementation, or independent release verdicts.

## Owner / consumers
Owner: 04-platform. Consumers: 18-validation, CI/release engineering and all platform adapter owners.

## Allowed / forbidden dependencies
Allowed: 03-contracts test-facing interfaces, approved fixtures, isolated test resources and environment metadata. Forbidden: tests that depend on a developer's personal desktop state; unrecorded real credentials; production user data; silent skip when a required Windows runner is unavailable.

## Inputs / outputs
Inputs: OS/build, architecture, Python implementation/version, dependency lock, MT5 build where required, desktop/session/display metadata, permissions, locale and fixture set. Outputs: immutable test-environment manifest, run result, logs and evidence references.

## Contract
Every platform integration result records exact environment tuple and commit SHA. Unit tests use deterministic fakes; adapter contract tests verify fakes and real adapters against the same interface; real Windows tests run in a controlled desktop session. Tests requiring MT5 must explicitly declare that dependency. Missing environment is NOT RUN/NOT PROVEN, never PASS.

## Failure / uncertainty
Unavailable runner, mismatched build, missing permission, inaccessible desktop, missing fixture or incomplete artifact is a failed evidence gate. Do not silently downgrade an integration test to a mock and report it as equivalent.

## Security / privacy
Use synthetic or explicitly approved redacted screenshots and data. Secrets are injected through protected CI mechanisms and never stored in fixtures or logs. Test artifacts have retention and access controls.

## State / concurrency
Each run owns isolated temporary directories, processes and desktop sessions. Parallel tests must not share a mutable MT5 instance, input device or global OCR configuration unless isolation is proven.

## Lifecycle
Provision, verify, execute, collect evidence, clean up and attest environment. Cleanup failure is recorded and blocks a clean-run claim.

## Traceability
Constitution §§6–10, 8–10, 19, 22–24, 26–30, 40. Supporting CAPs: CAP-QUAL-001, CAP-VAL-001, CAP-OPS-001, and CAP-OBS-001/002 for real terminal/capture tests.

## Required tests
Environment manifest validation; deterministic fixture replay; clean runner; missing MT5; desktop locked/disconnected; locale/DPI variation; artifact redaction; parallel isolation; cleanup failure; exact matrix coverage; test skip audit.

## Acceptance
Requires reproducible CI runs and actual Windows evidence for all claimed platform behaviors. NOT PROVEN.

## Benchmark rubric
Compare test isolation and parametrization with pytest; environment reproducibility with uv; image fixture handling with Pillow. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
