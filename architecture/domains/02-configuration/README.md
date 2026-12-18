# 02 — Configuration

**Document ID:** CFG-012  
**Document type:** Domain index and ownership boundary  
**Owner:** Configuration Architecture  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED  
**Acceptance:** NOT PROVEN  
**Release:** BLOCKED until all applicable mandatory gates PASS  
**Branch:** `02-configuration`

## 1. Domain responsibility

Own the acquisition, parsing, validation, resolution, immutable publication and lifecycle of application configuration. Configuration provides validated settings and safe references to other domains; it does not own business behavior, platform detection, authorization decisions or runtime actions.

## 2. Explicit exclusions

- No trading recommendation or order decision.
- No order execution, account-changing action or bypass of human confirmation.
- No direct MT5 API/MQL5 bridge or external market-data acquisition.
- No domain may read arbitrary environment variables, configuration files or secret stores directly.
- No plaintext secret storage or secret material in snapshots/logs/evidence.
- No Android runtime activation in the current phase; Android remains future-reserved.
- No implementation or acceptance claim is implied by these specifications.

## 3. Specification inventory

| ID | File | Exclusive responsibility |
|---|---|---|
| CFG-001 | [Configuration file loading](loading/configuration_file_loading.md) | Safe, bounded file acquisition and parsing boundary |
| CFG-002 | [Configuration lifecycle](loading/configuration_lifecycle.md) | Startup state machine and publish/failure lifecycle |
| CFG-003 | [Source precedence](loading/configuration_source_precedence.md) | Deterministic source conflict and precedence resolution |
| CFG-004 | [Environment variables](loading/environment_variable_loading.md) | Exact allowlisted environment mapping and strict conversion |
| CFG-005 | [Platform profiles](profiles/platform_profile_resolution.md) | Resolve profile from verified platform identity and compatibility evidence |
| CFG-006 | [Runtime profiles](profiles/runtime_profile_selection.md) | Explicit deployment posture without weakening safety |
| CFG-007 | [Snapshot and reload policy](runtime/runtime_configuration_reload_and_snapshot_policy.md) | Immutable generations, atomic publication and disabled-by-default reload |
| CFG-008 | [Secret references](secrets/secret_reference_policy.md) | Opaque secret references, provider authorization and redaction |
| CFG-009 | [Configuration errors](validation/configuration_error_policy.md) | Stable typed configuration errors and safe diagnostics |
| CFG-010 | [Configuration schema](validation/configuration_schema.md) | Canonical field registry, types, defaults, bounds and compatibility |
| CFG-011 | [Unknown-key policy](validation/unknown_key_policy.md) | Strict unknown/deprecated/extension key handling |

CFG-012 is this index and domain boundary. It is not a second schema registry and does not duplicate field definitions.

## 4. Ownership and consumers

- Exclusive owner: Configuration Architecture.
- CFG-001..004 own source acquisition and resolution policies.
- CFG-005..006 own platform/runtime profile selection policies; verified platform identity itself belongs to 04-platform.
- CFG-007 owns immutable snapshot generation and reload lifecycle.
- CFG-008 owns secret-reference resolution boundary; concrete provider selection requires an approved ADR.
- CFG-009..011 own validation diagnostics, schema registry and unknown-key policy.
- Other domains may consume only the published, validated immutable configuration contract. They may not import loader internals or access raw sources.

## 5. Allowed dependencies

- Normative Engineering Constitution 2026.
- PH-01 Capability Acceptance Matrix.
- Approved ADRs and the canonical cross-domain contracts owned by 03-contracts.
- Verified platform identity contract from 04-platform.
- Standard library/runtime facilities only through declared ports/adapters where required.

## 6. Forbidden dependencies

- Configuration must not import domain internals from other domains.
- Configuration must not own MT5 window/process identity, visual interaction, chart semantics, market data, drawing ownership or analysis decisions.
- No circular dependency; no domain-to-domain access to raw configuration sources.
- No unapproved secret provider, arbitrary file path, ambient environment access or implicit fallback.

## 7. Canonical field ownership

CFG-010 is the only owner of the product configuration-field registry. Each registered field must define a stable ID/name, owner, purpose, exact type, requiredness, explicit default/no-default, bounds/units, allowed sources, precedence/merge semantics, sensitivity/redaction, mutability, platform/profile applicability, schema version, deprecation/migration policy, error code and acceptance tests.

The current normative sources do not contain a complete product-specific key inventory. Therefore actual key names, defaults, numeric limits and enum values remain OPEN; they must not be invented in this index or in consuming specifications.

## 8. Non-configurable safety invariants

Configuration sources and profiles cannot override:
- `automated_order_execution = false`;
- `human_confirmation_required = true`;
- denial of buy, sell, close, modify, new-order, one-click and equivalent order actions.

These invariants are enforced by the Safety/Interaction boundary. A configuration test alone does not prove runtime enforcement; PH-01 G-SAFE and relevant interaction tests must do so.

## 9. Platform and Python compatibility

- Windows is the primary MT5 UI runtime target; exact supported Windows/Python/native dependency combinations require a verified matrix.
- Linux/macOS support is capability-specific and must not imply MT5 UI support without adapter and target evidence.
- Android is future-reserved and disabled.
- ADR-PLAT-001 (04-platform) records the approved product policy: Python >=3.13; Python 3.12 is unsupported; later stable minor releases are evaluation-only until the full mandatory matrix passes. Constitution §§4 and 19 have been harmonized with this decision in the owning `01-foundation` branch. Configuration metadata, lock constraints and CI matrices in this domain must still be aligned with the ADR. No runtime compatibility claim is accepted until exact OS/Python/dependency tuples pass the required evidence matrix.

## 10. State, concurrency and lifecycle

Published configuration is immutable and generation-bound. A candidate is not visible until all source, schema, profile and security checks pass. Failure or cancellation before publication leaves the current generation unchanged. Runtime reload is DISABLED unless CFG-007 receives an approved ADR and target-level conformance evidence. Resource budgets and timeouts remain OPEN until workload measurements are approved.

## 11. Security and privacy

Apply least privilege, exact allowlists, path containment, bounded parsing, secret-reference-only configuration, redacted diagnostics and data minimization. Never include secret material in source control, snapshots, logs, screenshots, telemetry or test artifacts. Provider outage or authorization failure must not trigger an implicit fallback.

## 12. Normative traceability and CAP mapping

- Engineering Constitution §4: Python compatibility policy.
- Engineering Constitution §27: typed/validated configuration, deterministic source handling, no secrets in sample config, immutable runtime config and designed reload lifecycle.
- PH-01 §2 gates: G-SAFE, G-LIFECYCLE, G-PRIVACY and G-TRACE as applicable.
- CAP-OPS-001: actual configuration resource lifecycle, cancellation, timeout and cleanup.
- CAP-QUAL-001: reproducible build/CI, quality/security checks and architecture enforcement.
- CAP-VAL-001: independent, commit-bound acceptance evidence.
- PH-01 does not define a dedicated Configuration CAP. Do not invent one. CAP-INT-001/002 are interaction capabilities and are not direct Configuration CAPs.

## 13. Domain-wide acceptance

Acceptance requires:
1. Complete CFG-010 field registry with zero missing mandatory metadata and zero duplicate IDs/keys.
2. Approved ADRs for source precedence, environment allowlist, file format/path policy, numeric resource ceilings, secret provider, platform/runtime matrix and reload behavior. Python minimum policy is recorded in ADR-PLAT-001 and Constitution §§4 and 19 are harmonized; metadata/lock/CI alignment and runtime compatibility evidence remain mandatory.
3. Contract tests for all source combinations, type/bounds, conflicts, profiles, secrets, unknown keys, errors, immutability and lifecycle.
4. Proof that invalid/ambiguous mandatory configuration fails closed before MT5 interaction is enabled.
5. Proof that all safety invariants remain non-configurable across every source/profile.
6. Architecture report proving no prohibited source access or dependency cycle.
7. Test/evidence artifacts bound to exact commit, schema version, environment, tool versions and independent verifier.

A document title, file count, benchmark comparison or test-file existence is not acceptance evidence. Any missing mandatory item means NOT PROVEN and BLOCKED.

## 14. Benchmark comparison (non-ranking)

Relevant practice references: Pydantic for typed validation and explicit field constraints; Django for deployment configuration boundaries; CPython/packaging guidance for interpreter compatibility; OpenTelemetry Python for resource lifecycle and diagnostics. This is a domain-specific review rubric, not a claim of equivalence, superiority or global ranking.

## 15. Open decisions

- Complete product-specific configuration key registry.
- Source classes, trust tiers, precedence and merge rules.
- Environment namespace and exact allowlist.
- File format, encoding, canonical roots, path/symlink policy and numeric parser limits.
- Numeric ceilings and deadlines based on target workload.
- Approved secret provider(s), caller identity, expiry, rotation and revocation semantics.
- Exact supported OS/Python/native dependency matrix.
- Runtime profile IDs and capability matrix.
- Whether reload is enabled; rollback and consumer-generation compatibility.
- Cross-domain completion of ADR-PLAT-001: align metadata/lock/CI in 02-configuration and attach runtime compatibility evidence for each claimed stable Python minor.

## 16. Review status

**Specification:** Domain index and ownership boundary corrected.  
**Implementation:** NOT IMPLEMENTED.  
**Acceptance:** NOT PROVEN.  
**Release:** BLOCKED.  
**Change scope:** Existing `02-configuration` branch only; no new branch, no main change, no merge.
