# BridgeLink — Release Notes

## v1.0.7 (Build 14) — Android & macOS

BridgeLink **v1.0.7** improves the in-app update experience on both Android and macOS, restores consistent **System / Light / Dark** appearance handling on macOS, and keeps full protocol and pairing compatibility with v1.0.6, v1.0.5, and v1.0.4.

---

### Android Changes (`v1.0.7`, `versionCode 14`)
- **Seamless Update Continuation After Install Permission:** When returning from Android's `ACTION_MANAGE_UNKNOWN_APP_SOURCES` settings screen, BridgeLink re-checks `PackageManager.canRequestPackageInstalls()` via both the Activity Result callback and `onResume()`, then automatically launches the Android package installer for the verified pending APK.
- **Persistent Pending Update State:** Pending update metadata survives Activity recreation and process death and is reconciled automatically on startup/resume.
- **Clear Contextual Update Actions:** Distinct states and actions for `Update available` (**Update**), `Update downloaded` (**Install update**), `Permission required` (**Allow installation**), `Installation launched` / `Installing` (disabled status), `Installation cancelled` (**Retry installation**), and `Update failed` (**Retry installation** when a verified APK is present).
- **Duplicate-Session Guards:** Guards prevent repeated `PackageInstaller` dialogs on rapid taps or repeated `onResume()` callbacks while preserving strict package ID, newer `versionCode`, and signing-certificate checks.
- **`FileProvider` Update Path:** Added `files/updates/` to `file_paths.xml`.

### macOS Changes (`v1.0.7`, Build `14`)
- **Update/Install Button Visibility & State-Management Fixes:** Added a single-source-of-truth action model (`MacUpdatePrimaryAction`) in `UpdateService` and `UpdatesSettingsCard`:
  - Ad-hoc-signed builds now display a prominent **Download from GitHub** primary button in `.updateAvailable` (opening the validated GitHub Releases URL) instead of hiding the action button, without weakening the fail-closed automatic-install policy.
  - `.checking`, `.downloading`, `.verifying`, and `.installing` disable **Check for Updates**; `.installing` displays a disabled **Installing…** indicator.
  - `.readyToInstall` shows **Open DMG to Install** + **Show in Finder**; `.waitingForConfirmation` shows **Open DMG Again** + **Show in Finder**.
  - `.updateFailed` exposes contextual recovery actions (**Open DMG to Install**, **Retry Download**, or **Download from GitHub**).
  - Background update checks (`checkForUpdates(manual: false)`) no longer overwrite active pending update states, and `openVerifiedDmgForInstall()` ignores calls while `.installing`.
- **System / Light / Dark Appearance Fix:** Ensures `preferredColorScheme` and `applyAppearance()` are consistently applied across the main workspace, menu bar popover, and settings using `bridgelink_appearance_mode`.
- **Clearer Manual Update Guidance:** Added a 4-step **How to install safely** panel explaining how to quit BridgeLink (`⌘Q`), replace `BridgeLink.app` in `/Applications`, and reopen while preserving Keychain identity and paired devices.
- **Security Preserved:** Ad-hoc signed builds continue to fail closed for automatic installation and require manual DMG download with SHA-256 verification.

---

### Verified Build Artifacts

#### Android
- **File:** `downloads/android/BridgeLink-v1.0.7-android.apk`
- **Package / Version:** `com.devlink.android` — `1.0.7` (`versionCode 14`, `minSdk 29`, `targetSdk 35`, `compileSdk 36`)
- **ABIs:** `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` (release build)
- **Size:** `69,115,636` bytes (`69.1 MB`)
- **Signing:** APK Signature Scheme v2 (`RSA 4096-bit`, same certificate as v1.0.6 and v1.0.5)
- **Signer Certificate SHA-256:** `9d79c938b46d89f1e63dc20ce48db9de470d9dbede63e879c92d42b8bda67073`
- **APK SHA-256:** `e33c65e334f289aa22900ffb8972cf6b0e760167e2a8f9d8aa2c95783a6237da`

#### macOS
- **File:** `downloads/macos/BridgeLink-v1.0.7-macos-arm64.dmg`
- **Bundle ID / Version:** `com.devlink.macos` — `1.0.7` (Build `14`, macOS `13.0+`)
- **Architecture:** Apple Silicon (`arm64`)
- **Size:** `2,618,886` bytes (`2.6 MB`)
- **Signing:** Ad-hoc signed (`TeamIdentifier=not set`), **not Apple-notarized**
- **DMG SHA-256:** `1ed37ef2e3554386fc3734ec8b74e01d5906c8747aa35bfcbcf8a2ad54f06644`

All checksums are listed in [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

---

### Google Play Protect Sideloading Note
BridgeLink retains `DevLinkAccessibilityService` (`BIND_ACCESSIBILITY_SERVICE`) solely for opt-in remote gesture control during screen sharing (`canRetrieveWindowContent="false"`, no event subscriptions). Because BridgeLink is distributed directly from GitHub rather than Google Play, Google Play Protect's Enhanced Fraud Protection may still warn or block sideloaded installs of any APK declaring `BIND_ACCESSIBILITY_SERVICE`. Do not disable Play Protect; verify SHA-256 checksums before installing. See [`docs/SECURITY.md`](docs/SECURITY.md) for details.

### Compatibility & Upgrade Notes
- **Cross-Device Compatibility:** Fully compatible with v1.0.6, v1.0.5, and v1.0.4 peers (identical TLS protocol, port `53317`, mDNS `_devlink._tcp`, and heartbeat constants).
- **Android Upgrade Path:** Signed with the same permanent RSA-4096 release key as v1.0.6 and v1.0.5 — in-place upgrades preserve all app data and pairings.
- **macOS Signing & Gatekeeper:** Ad-hoc signed and not Apple-notarized. Automatic in-app installation remains disabled for ad-hoc builds; use the **Download from GitHub** button and verify the SHA-256 checksum before installing.
- **Verification Scope:**
  - Android: `UpdateFlowTest` (9/9), `UpdatePolicyTest` (6/6), `lintDebug`, `apksigner` v2 certificate verification, and `aapt2` metadata check passed.
  - macOS: `MacUpdatePolicyTestRunner` (114/114), `SwiftProtocolTestRunner` (135/135), debug & release builds, `codesign --verify --deep --strict`, `lipo -archs` (`arm64`), `hdiutil verify` (`VALID`), and mounted-DMG inspection passed.
  - A live macOS DMG drag-and-drop replacement/relaunch test into `/Applications/BridgeLink.app` was not performed during packaging.
