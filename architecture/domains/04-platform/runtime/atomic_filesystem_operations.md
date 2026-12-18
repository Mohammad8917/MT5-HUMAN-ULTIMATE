# Atomic Filesystem Operations

**Specification ID:** PLAT-RUNTIME-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## Responsibility
Specify safe atomic creation/replacement and durability expectations for platform-managed files on Windows.

## Non-responsibilities
Does not define persistence schemas, database transactions, backup policy, application layout or business data ownership.

## Owner / consumers
Owner: 04-platform. Consumers: 02-configuration, 15-persistence and packaging/release through a platform-neutral filesystem port.

## Dependencies
Allowed: standard-library filesystem primitives behind a typed adapter; approved path policy. Forbidden: arbitrary shell commands, unvalidated paths, direct writes from domain logic, assumptions that rename/replace semantics are identical across filesystems.

## Inputs / outputs
Inputs: canonical destination, bytes or stream, expected version/hash, permissions, durability requirement and cancellation/deadline. Outputs: committed file identity/hash or a typed failure with the prior-state guarantee.

## Contract
Write to a securely created same-volume temporary file; flush according to the declared durability level; validate content; atomically replace only where platform/filesystem semantics support it; preserve or restore prior content on failure where guaranteed. The contract must explicitly distinguish atomic visibility from crash durability.

## Errors / uncertainty
Access denied, disk full, sharing violation, antivirus lock, cross-volume operation, interrupted write and failed replace are explicit errors. Unknown final state is UNKNOWN; caller must reconcile before retry.

## Security
Enforce path containment, reject traversal and untrusted reparse-point escape, use restrictive permissions, prevent symlink races, and avoid predictable temporary names. No secrets in error text.

## Concurrency / state
Concurrent writers require version checks, exclusive coordination or compare-and-swap semantics. Last-writer-wins is forbidden unless explicitly approved by the owning data contract.

## Lifecycle
Temporary files are owner-scoped and cleaned on success/failure. Startup recovery may inspect stale temp files only under a documented ownership and integrity policy; never delete ambiguous user files.

## Traceability
Constitution §§7–10, 8, 22–24, 27–30, 40. Supporting CAPs: CAP-DATA-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001.

## Tests
Fault injection at create/write/flush/replace; disk-full simulation; process termination; concurrent writers; cross-volume paths; ACL denial; reparse-point attack; recovery after interrupted commit; preservation of prior valid file.

## Acceptance
Requires Windows filesystem integration evidence across supported filesystems and reproducible crash/fault tests. NOT PROVEN.

## Benchmark rubric
Compare deterministic filesystem and packaging practices with CPython and uv; test discipline with pytest. No ranking claim.

**Implementation:** NOT IMPLEMENTED. Release BLOCKED.
