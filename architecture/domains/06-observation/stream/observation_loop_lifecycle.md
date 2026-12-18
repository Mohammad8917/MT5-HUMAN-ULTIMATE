# Observation Loop Lifecycle

**Specification ID:** OBS-STREAM-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.  
**Acceptance:** NOT PROVEN. Release BLOCKED until all applicable CAP gates PASS.

## 1. Single responsibility
Define the lifecycle state machine and coordination invariants for one 06-observation stream, from capture-request admission through frame processing, publication of a terminal observation result, cancellation and shutdown. This specification owns lifecycle semantics only; it does not implement capture, image processing, OCR, scheduling infrastructure or persistence.

## 2. Ownership and boundaries
- **Domain owner:** 06-observation.
- **Allowed consumers:** 04-platform capture adapter (through its approved port), 07-terminal identity contracts, 08-chart observation consumers, 15-persistence ports, 16-application orchestration and 18-validation.
- **Allowed dependencies:** immutable public contracts from 03-contracts; approved capture metadata from 04-platform; terminal identity/generation metadata from 07-terminal; persistence ports from 15-persistence.
- **Forbidden dependencies:** direct OS/window APIs; MT5 Python API; MQL5 bridge; broker/network market-data clients; direct database access; UI/presentation modules; another domain's private implementation; circular dependencies; global mutable stream state.
- The composition root may wire concrete adapters but must not bypass this lifecycle contract.

## 3. Lifecycle state model
Each stream instance has a stable stream ID, monotonically increasing stream generation and exactly one authoritative state.

| State | Meaning | Permitted next states |
|---|---|---|
| CREATED | Identity and immutable policy snapshot allocated; no work admitted | STARTING, CANCELLED, FAILED |
| STARTING | Dependencies and bounded resources are acquired | RUNNING, FAILED, STOPPING |
| RUNNING | Capture requests may be admitted under policy and resource limits | DEGRADED, STOPPING, FAILED |
| DEGRADED | Stream is alive but one or more declared quality/throughput guarantees are not met | RUNNING, STOPPING, FAILED |
| STOPPING | Admission is closed; work is drained or cancelled under deadline | STOPPED, FAILED |
| STOPPED | Resources released; no further work may publish | terminal |
| CANCELLED | Cancellation completed before normal operation or while safely aborting | terminal |
| FAILED | Terminal failure with classified cause and cleanup outcome | terminal |

Unlisted transitions are invalid and must be rejected with a typed lifecycle error. A restart creates a new generation; it never reactivates a terminal generation. FAILED does not silently transition to RUNNING.

## 4. Request, processing and publication contract
Every admitted work item carries stream ID/generation, unique request/frame/evidence identifiers as applicable, target identity reference and generation, capture sequence and timestamp, immutable observation-policy version, cancellation/deadline context, and correlation/trace reference.

Admission is atomic with respect to stream state and resource budget. Requests submitted after admission closes are explicitly rejected. Work from an obsolete stream or target generation must not publish as current.

A result is publishable only when:
1. The source frame passed integrity and freshness validation.
2. Processing lineage is complete to the degree required by the result type.
3. Required image/OCR quality and semantic checks have explicit outcomes.
4. The result references exact source evidence and policy/engine versions.
5. Stream and target generations still match the request.
6. Cancellation/deadline policy permits publication.

Partial, timed-out, cancelled, failed, stale or superseded work remains explicitly classified. It must never be silently converted into a successful observation.

## 5. Concurrency and state ownership
- Lifecycle transitions are serialized per stream or protected by an equivalent atomic transition mechanism.
- Frame processing may be concurrent; each task has immutable request context and independent result identity.
- Completion order may differ from capture order; sequence metadata is preserved and ordering policy is applied before downstream publication.
- No worker may mutate another worker's frame, lineage or result.
- Shared queues and buffers obey backpressure_and_drop_policy.md; memory and item counts are bounded.
- Correctness must not rely on the CPython GIL. Thread/process safety is explicit and must remain correct under supported free-threaded runtimes if they enter the supported matrix.
- A callback or consumer failure must not corrupt lifecycle state or strand owned resources.

## 6. Cancellation, timeout and shutdown
Cancellation is cooperative but bounded by a declared deadline. It must stop new admission for the cancelled scope, signal in-flight work, prevent stale completion from publishing as current, record each task's terminal outcome, and release resources on every path.

Shutdown order:
1. Atomically enter STOPPING and reject new work.
2. Stop/close the capture producer through its owned port.
3. Signal workers and apply the configured drain/cancel policy.
4. Account for accepted, completed, rejected, dropped and unresolved work.
5. Close stream-owned buffers and handles.
6. Emit the final lifecycle record through the approved port.
7. Enter STOPPED only when cleanup postconditions are proven.

If cleanup cannot be proven, final state is FAILED with explicit unresolved-resource metadata. No false STOPPED status. Numeric deadlines, queue limits, worker counts and throughput targets remain OPEN until benchmarked and approved for declared target hardware.

## 7. Errors and uncertainty
Typed failure categories distinguish at least: invalid transition, dependency unavailable, identity-generation mismatch, admission closed, capacity exhausted, capture failure, processing failure, consumer failure, cancellation, deadline exceeded, shutdown timeout and cleanup failure.

An unknown task outcome is UNKNOWN, not success. Stream health exposes degraded/failed state and unresolved work. Error reporting must not leak image payloads or secrets.

## 8. Security and privacy
Enforce bounded admission and payload sizes. Do not accept caller-controlled stream generations or forgeable completion tokens. Keep raw frames out of ordinary logs; refer to protected evidence IDs/hashes. Apply approved retention/access controls. No lifecycle transition authorizes chart actions or order-related UI operations.

## 9. Inputs and outputs
**Inputs:** validated capture request; target identity/generation; immutable policy snapshot; cancellation/deadline; resource-budget configuration; producer/consumer port outcomes.

**Outputs:** lifecycle transition events; admission decisions; task terminal statuses; bounded stream-health snapshot; final cleanup report. Every output includes stream/generation identity and correlation metadata.

## 10. Traceability
- **Primary capability:** CAP-OBS-002 (fresh visual capture and bounded stream lifecycle).
- **Supporting capabilities:** CAP-OBS-001 (target identity prerequisite), CAP-VIS-001 (valid visual observation), CAP-OPS-001 (resource lifecycle), CAP-QUAL-001 (quality controls), CAP-VAL-001 (independent validation).
- **Primary requirement:** 06-observation/requirements/section-10-evidence-and-audit-contract/requirement.md; also applicable cross-cutting lifecycle, provenance, resource-bound and validation requirements in the normative 41-section set.
- **Governing documents:** Engineering Constitution 2026 §§6–10, 17, 22–24, 27–30, 40–41; PH-01 Capability Acceptance Matrix §§1–2 and CAP-OBS-002; Advanced Market Structure specification §2 for the visual-evidence boundary.
- These links are traceability references, not proof of implementation or acceptance. The central traceability register must resolve exact 41-section requirement IDs before release.

## 11. Required verification
**Unit/state-machine:** every allowed and forbidden transition; concurrent transition races; terminal-state immutability; generation increments; admission races with STOPPING/cancellation; completion after cancellation/deadline cannot publish.

**Fault injection/integration:** producer failure in STARTING/RUNNING; worker and consumer exceptions; dependency loss; queue saturation; cancellation while waiting/capturing/processing/publishing; shutdown under load; bounded drain; cleanup failure; repeated shutdown; target-window generation change; out-of-order completion; evidence persistence unavailable.

**Resource/runtime:** assert upper bounds for queued items, bytes, workers and in-flight frames; prove handles/buffers release on every terminal path; measure shutdown latency and memory under target load. Thresholds remain OPEN pending benchmark approval. Exercise supported Windows/MT5 targets; mocks prove state-machine behavior only.

## 12. Acceptance evidence
Required artifacts: exact commit/build/configuration; lifecycle transition traces; task accounting; fault-injection transcripts; resource measurements; target OS/MT5 identity; evidence hashes; independent validation report.

Acceptance is NOT PROVEN until CAP-OBS-002 and all applicable cross-capability gates PASS with reproducible evidence. A green unit-test suite or mocked producer is insufficient for target-runtime acceptance.

## 13. Benchmark rubric
Compare lifecycle/cancellation semantics with CPython runtime behavior; resource-bound and deterministic test practices with pytest; trace/correlation conventions with OpenTelemetry Python; bounded image workload handling with Pillow-adjacent processing patterns. This is a domain-specific rubric, not a ranking claim.

**Implementation:** NOT IMPLEMENTED. **Acceptance:** NOT PROVEN. **Release:** BLOCKED.
