# Android Packaging

**Status:** PLANNED — NOT IMPLEMENTED

## Responsibility
Define the future Android package and installation contract for MT5-HUMAN-ULTIMATE.

## Scope
- Android package format and supported OS/device requirements.
- Installation, upgrade, rollback, and uninstall behavior.
- App permissions and least-privilege requirements.
- Secure storage, application lifecycle, and background-execution constraints.
- Package signing, artifact integrity, and release provenance.
- Device compatibility and installation acceptance tests.

## Constraints
- Android is a future target; no APK or Android implementation is produced in this phase.
- Do not assume Windows desktop UI automation can be reused on Android.
- Request only permissions justified by an approved capability.
- No trading execution or unauthorized remote control.

**Acceptance:** OPEN until implementation and device-based evidence exist.
