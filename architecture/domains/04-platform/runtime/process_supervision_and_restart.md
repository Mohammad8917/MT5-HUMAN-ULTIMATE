# Process Supervision and Restart Policy

**Specification ID:** PLAT-RUNTIME-009  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Define supervision boundaries for child processes owned by the application, including identity validation, health observation, termination and explicitly approved restart behavior.

## Non-responsibilities
Does not launch or control the MT5 terminal itself unless a separate terminal-domain contract authorizes the specific user-visible lifecycle operation. Does not restart arbitrary third-party applications or perform trading actions.

## Owner / consumers
Owner: 04-platform for generic process supervision. Consumers: 07-terminal and 16-application through process contracts; terminal identity and user authorization remain terminal/safety ownership.

## Allowed / forbidden dependencies
Allowed: structured OS process APIs and typed process identity contracts. Forbidden: shell command concatenation; process-name-only identity; kill-all patterns; hidden elevation; restart loops; MT5 API/MQL5 access.

## Inputs / outputs
Inputs: executable identity/path policy, arguments as structured tokens, expected owner, working directory, environment allowlist, restart policy and deadline. Outputs: process identity snapshot, exit status, lifecycle event and restart decision/evidence.

## Contract
A process is identified by more than its display name: canonical executable identity, PID plus creation-time/start identity, and validated owner context. PID reuse must be detected. Restart is disabled by default and may be enabled only for an explicitly owned helper with an idempotent startup contract and approved policy. MT5 terminal restart is not implied.

## Failure / uncertainty
Executable mismatch, access denied, unexpected exit, hung process, PID reuse, orphan process or unknown termination state is explicit. Never terminate a process when identity is ambiguous.

## Security
No shell; validate executable path and arguments; minimize inherited environment; protect secrets; least privilege; prevent path substitution and executable hijack. Log redacted command identity, not secret arguments.

## State / concurrency
One supervisor owns each process lifecycle. Concurrent start/stop requests are serialized and idempotent. Child process handles are not shared without an explicit contract.

## Lifecycle
Start, verify identity, monitor, request graceful stop, wait boundedly, escalate only under approved policy, confirm exit and release handles. Restart budget, backoff and crash-loop detection must be bounded.

## Traceability
Constitution §§2, 6–10, 22–24, 26–30, 40. Supporting CAPs: CAP-OBS-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001. Terminal-specific acceptance remains owned by 07-terminal.

## Tests
Executable spoofing; PID reuse; start race; crash; hung process; graceful stop; forced stop policy; orphan detection; environment leakage; argument injection; permission failure; no restart storm; MT5 process protected from generic supervisor.

## Acceptance
Requires Windows process integration tests, security review and fault-injection evidence. NOT PROVEN.

## Benchmark rubric
Compare process/runtime semantics with CPython and subprocess security practice; lifecycle and fault tests with pytest. Not a ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
