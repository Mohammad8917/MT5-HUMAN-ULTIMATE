# Delivery and Release

**Status:** PLANNED — NOT IMPLEMENTED

## Responsibility
Own the packaging, installation, compatibility declarations, release artifacts, versioning, and distribution process for supported client platforms.

## Platform targets
- Windows desktop: planned installation and upgrade path.
- Android: planned installation and upgrade path; future platform, not currently implemented.

## Boundaries
- This area defines delivery only; it does not own application behavior or platform adapters.
- Platform-specific implementation belongs behind the platform domain's approved contracts.
- No installer, APK, executable, package, auto-updater, signing key, or release pipeline is created by this architecture document.
- Do not claim a platform is supported until its compatibility and acceptance evidence pass.

## Required future evidence
- Supported OS/device versions and architecture.
- Reproducible build and artifact provenance.
- Code-signing / package-signing and integrity verification.
- Install, upgrade, rollback, uninstall, and recovery tests.
- Release authorization and artifact publication controls.

## Structure
- `packaging/windows/`: Windows package and installer requirements.
- `packaging/android/`: Android package and installation requirements.
- Release and compatibility policy remain owned here until their scope justifies separate modules.

All items remain **PLANNED — NOT IMPLEMENTED**.
