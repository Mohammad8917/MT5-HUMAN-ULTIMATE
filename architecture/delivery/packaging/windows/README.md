# Windows Packaging

**Status:** PLANNED — NOT IMPLEMENTED

## Responsibility
Define the future Windows desktop packaging and installation contract for MT5-HUMAN-ULTIMATE.

## Scope
- Installer and uninstall behavior.
- Upgrade and rollback strategy.
- Supported Windows versions and CPU architectures.
- Application files, configuration, logs, and user-data locations.
- Signing, artifact integrity, and release provenance.
- Installation and upgrade acceptance tests.

## Constraints
- No installer or executable is produced in this phase.
- Do not bundle secrets, credentials, or private signing material.
- Installation must not silently change MT5 settings or perform trading actions.
- Windows-specific behavior must remain behind the platform boundary.

**Acceptance:** OPEN until implementation and reproducible installation evidence exist.
