# Windows Application Layout

**Specification ID:** PLAT-PKG-001  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## 1. Single responsibility
Define the installed and development filesystem layout for the Windows desktop application, including separation of immutable application assets, mutable user data, logs, cache, temporary files and runtime artifacts.

## 2. Non-responsibilities
Does not build an installer, choose a packaging tool, define database schemas, own configuration precedence, or implement application startup.

## 3. Owner and consumers
Owner: 04-platform. Consumers: 02-configuration, 15-persistence, 16-application, diagnostics and release engineering through explicit path-provider contracts.

## 4. Allowed / forbidden dependencies
Allowed: platform-neutral path contract from 03-contracts; approved Windows path APIs behind this adapter; immutable configuration inputs. Forbidden: hard-coded user profile paths in domain code; writes beside installed binaries without explicit permission; current-working-directory dependence; arbitrary paths from untrusted input; direct cross-domain imports.

## 5. Inputs / outputs
Inputs: installation root, application identity/version, OS-provided user-data locations, portable-mode decision if formally approved, and path policy. Outputs: typed canonical locations with ownership, access mode, retention class and creation policy.

## 6. Layout invariants
- Program files are treated as immutable at runtime.
- User state, database, logs, cache and temporary files are stored in their separately declared locations.
- No secrets are stored in source tree, installation directory, logs or crash dumps.
- Every writable path is resolved and checked for containment, permissions and symlink/reparse-point policy.
- Upgrade must preserve user data; uninstall must follow an explicit data-retention policy and must not silently erase user evidence.
- Portable mode is not assumed; it requires an explicit product decision and separate security review.

## 7. Errors and uncertainty
Missing known-folder location, access denied, path collision, invalid path, disk full or failed containment check returns a typed error. No fallback to current directory or installation root without approved policy.

## 8. Security and privacy
Apply least privilege and restrictive ACLs. Prevent path traversal, junction/symlink escape, reparse-point abuse and insecure temporary-file creation. Minimize sensitive data and redact secrets from diagnostic paths. Avoid logging full user paths when they may expose identity.

## 9. State and concurrency
Path policy is immutable per application instance. Directory creation must be race-safe and idempotent. Concurrent writers must use explicit file ownership/locking or atomic replacement contracts.

## 10. Lifecycle
Define create-on-first-use, permission verification, atomic update, backup/restore coordination, retention and cleanup. Temporary artifacts must have bounded lifetime and deterministic cleanup.

## 11. Traceability
Constitution §§7–10, 22–24, 27–30, 40. Supporting CAPs: CAP-DATA-001, CAP-OPS-001, CAP-QUAL-001, CAP-VAL-001 where applicable.

## 12. Required tests
Test clean install, upgrade, non-admin user, Unicode and long paths, spaces, permission denial, path traversal, junction/symlink escape, concurrent directory creation, disk full, read-only install root, user-data preservation and uninstall retention policy.

## 13. Acceptance evidence
Record exact Windows build, installation layout, ACLs, resolved paths, upgrade/rollback test, data-preservation results and artifact SHA. No layout is accepted from a developer-only manual run.

## 14. Benchmark rubric
Compare packaging and path reproducibility with uv and CPython platform conventions; compare validation style with pytest. This is a focused review rubric, not a ranking claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. Release BLOCKED until layout and data-preservation gates pass.
