# Windows Installer Boundary

**Specification ID:** PLAT-PKG-002  
**Status:** SPECIFICATION — NOT IMPLEMENTED; NOT ACCEPTED.

## 1. Single responsibility
Define security, lifecycle and evidence requirements for a future Windows installer/update/uninstaller boundary. Packaging is a release-stage deliverable; this document does not select or implement an installer technology.

## 2. Non-responsibilities
Does not install or control MT5, modify broker/terminal settings, elevate privileges by default, execute trades, or define application update policy beyond the installer boundary.

## 3. Owner and consumers
Owner: 04-platform. Consumers: release engineering, 02-configuration, 15-persistence and 16-application through versioned installation/runtime contracts.

## 4. Allowed / forbidden dependencies
Allowed: approved build artifacts, signed manifests, application layout policy and platform installer APIs selected by a later ADR. Forbidden: arbitrary post-install scripts; downloading and executing unverified payloads; changing MT5 files/settings; requiring administrator rights without documented necessity; bundling credentials or secrets.

## 5. Inputs / outputs
Inputs: signed release artifact, version and provenance manifest, target OS/architecture, installation mode and explicit user choice. Outputs: auditable install/update/uninstall result and structured failure details.

## 6. Required behavior
Installer must verify artifact integrity and signer identity according to the approved release policy; support clean installation and supported upgrade paths; preserve user data by default; provide a defined rollback/failure-recovery strategy; avoid silently downgrading; and expose installed version/provenance for diagnostics.

## 7. Error handling
Signature/integrity mismatch, insufficient permission, disk failure, locked files, unsupported OS, interrupted update or rollback failure must stop safely and leave a recoverable state. Partial installation must never be reported as success.

## 8. Security and privacy
Least privilege; no shell injection; no secret persistence; no unexpected network retrieval; secure temporary staging; signed artifacts; explicit consent for optional components; auditable privilege elevation; no telemetry beyond approved privacy policy.

## 9. State and lifecycle
Installer operations must be idempotent where possible and transactional or compensatable where full atomicity is impossible. Define install, upgrade, repair, rollback and uninstall states. Running application processes and open databases must be handled through a documented shutdown/backup protocol.

## 10. Traceability
Constitution §§7–10, 22–24, 27–30, 40 and PH-01 release-stage requirements. Supporting CAPs: CAP-QUAL-001, CAP-DATA-001, CAP-OPS-001, CAP-VAL-001. These CAPs require their own evidence; installer documentation does not satisfy them.

## 11. Required tests
Signature tampering; corrupted artifact; interrupted install/update; insufficient rights; locked files; upgrade from every supported prior version; rollback; user-data preservation; uninstall retention; malicious path; no network; clean offline install where required; supported Windows matrix.

## 12. Acceptance evidence
Reproducible signed artifact, SBOM/provenance, installer logs with secrets redacted, clean-install/upgrade/rollback test results, exact OS/Python tuple and independent release review.

## 13. Benchmark rubric
Compare artifact reproducibility and environment isolation with uv, supply-chain and release testing with pytest and applicable OpenTelemetry provenance conventions. No ranking or parity claim.

**Acceptance:** NOT PROVEN. **Implementation:** NOT IMPLEMENTED. Release BLOCKED until installer and rollback gates pass.
