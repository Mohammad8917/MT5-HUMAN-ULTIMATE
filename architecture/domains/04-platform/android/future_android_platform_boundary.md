# Future Android Platform Boundary

**Specification ID:** PLAT-ANDROID-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## 1. Single responsibility
Define the architectural boundary for a possible future Android client without enabling Android support in the current Windows/PC product phase.

## 2. Non-responsibilities
This file does not specify an Android UI, mobile automation, terminal connectivity, remote execution, authentication, synchronization, installer, or release plan. It does not authorize an Android package or runtime dependency.

## 3. Owner and consumers
Owner: 04-platform. Consumers: architecture governance, 16-application and 17-presentation through approved cross-platform contracts only, and future platform planning. No current runtime consumer is authorized.

## 4. Allowed and forbidden dependencies
Allowed: 03-contracts platform-neutral interfaces and approved architecture decision records. Forbidden: Android SDK imports in current core packages; Android code depending on Windows adapters; direct MT5 integration; network/remote-control shortcuts; shared mutable state across clients; platform conditionals scattered through domain logic.

## 5. Inputs and outputs
Inputs: approved future-scope decision, capability requirements, threat model, platform lifecycle constraints, and contract compatibility review. Output: a reviewed platform-boundary decision and a list of contracts that would need platform-neutral semantics. No executable artifact is produced.

## 6. Contract and model constraints
A future client must consume the same versioned application/domain contracts or explicitly versioned compatible alternatives. Platform identity, lifecycle, permission state, background execution restrictions, display/input capabilities, and connectivity state must be explicit typed values. No implicit assumption of desktop window, mouse, keyboard, or persistent background execution is allowed.

## 7. Errors and uncertainty
Missing approval, unresolved security model, incompatible contract, unavailable permission, or unknown platform capability means FUTURE / BLOCKED. It must never silently fall back to remote desktop control or a less secure execution path.

## 8. Security and privacy
Before activation, require a separate threat model for mobile storage, device compromise, permissions, notifications, network transport, session expiry, secrets, and data retention. No credentials or screenshots may be exposed through logs or telemetry. No remote action can bypass human confirmation or the current prohibited-action policy.

## 9. State, concurrency and lifecycle
Future mobile lifecycle may suspend or terminate processes at any time. Any future design must be restart-safe, idempotent where applicable, bounded, and explicit about foreground/background behavior. Do not promise continuous monitoring from Android background execution.

## 10. Requirements and CAP traceability
Constitution §§2, 22, 36–37, 40. Current phase priority is Windows/PC; Android is FUTURE only. No current CAP is marked satisfied by this boundary. Future CAP mapping requires a separate approved scope decision.

## 11. Required tests and evidence
Architecture tests proving no Android dependency leaks into core; contract compatibility tests; threat-model review; permission/lifecycle tests on supported devices; privacy and secure-storage tests; signed build and release evidence. All are deferred until explicit future authorization.

## 12. Acceptance criteria
PASS only after a separately approved phase, complete requirements/CAP mapping, threat model, supported-device matrix, implementation, and independent tests. Current status remains NOT PROVEN and NOT IMPLEMENTED.

## 13. Benchmark rubric
When authorized, compare mobile lifecycle and platform isolation practices with relevant Android platform guidance and applicable modularity/testing practices from CPython, pytest and OpenTelemetry Python. This is not a ranking claim.

**Release gate:** BLOCKED for current phase; Android must remain absent/disabled.
