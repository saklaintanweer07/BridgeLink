# Security & Privacy Overview

## Local-First Trust Model
BridgeLink operates over your local Wi-Fi network without user accounts or developer-operated cloud servers. See [`../PRIVACY.md`](../PRIVACY.md) for details on GitHub update checks and third-party SDK telemetry (Google ML Kit on Android).

- **Encrypted Transport:** All control, clipboard, file, and screen data travels over **TLS 1.2–1.3** with pinned X.509 certificate fingerprints on TCP port `53317`.
- **Device Identity:** Each device generates a persistent self-signed X.509 certificate stored in **macOS Keychain** or **Android Keystore**. Private keys never leave your device.
- **Out-of-Band Pairing:** Pairing requires a single-use QR code (120-second expiry) or manual IP/port connection with explicit Mac-side approval.
- **Certificate Change Protection:** If a previously paired device presents a different certificate fingerprint, BridgeLink stops automatic reconnection and prompts you for explicit confirmation.
- **Safe File Transfers:** Incoming file names and relative paths are sanitized, staged safely, and **SHA-256 verified** before finalizing.
- **Privacy in Diagnostics:** Clipboard contents, passwords, OTPs, and private keys are never logged.

## Update Security Model (v1.0.7)
- **Official Source Restriction:** Both Android and macOS only query `https://api.github.com/repos/saklaintanweer07/BridgeLink/releases` and download exact versioned assets from official GitHub HTTPS hosts (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`).
- **Redirect Protection:** Redirects are validated hop-by-hop (maximum 5). HTTP downgrades, userinfo, non-443 ports, and untrusted hosts are rejected.
- **Prerelease & Platform Isolation:** Drafts and prereleases (`beta`, `alpha`, `rc`, `dev`) are ignored consistently on both platforms. Android only selects `BridgeLink-vX.Y.Z-android.apk`; macOS only selects architecture-compatible `BridgeLink-vX.Y.Z-macos-<arch>.dmg`.
- **Android Verification:** Verifies package ID, strictly newer `versionCode`, and matching APK signing certificate before handing off to Android's system installer.
- **macOS Verification & Current Limitation:** Verifies exact downloaded file size, optional `SHA256SUMS.txt` manifest, DMG integrity via `hdiutil`, non-symlink app bundle, bundle ID, version, architecture (`lipo -archs`), and `codesign --verify --deep --strict`.
  - When an installed macOS app is **Developer ID–signed**, BridgeLink pins the exact Team ID before allowing automatic installation handoff.
  - Because current macOS releases are **ad-hoc signed** (`TeamIdentifier=not set`) and **not Apple-notarized**, automatic in-app installation fails closed and directs users to download manually from GitHub Releases and verify the SHA-256 checksum.

## Notable OS Permissions
- **macOS — Local Network:** Used to discover paired devices on your Wi-Fi network.
- **macOS — Screen Recording / Accessibility *(optional)*:** Used only for Mac screen sharing and optional remote input control.
- **Android — Notifications / Foreground Service:** Keeps connection status and the **Send to Mac** clipboard shortcut available.
- **Android — Accessibility (`BIND_ACCESSIBILITY_SERVICE`, *optional*):** Used strictly for opt-in remote touch/gesture control during screen sharing (`canRetrieveWindowContent="false"` and no accessibility event subscriptions as of v1.0.6). Because BridgeLink is currently distributed directly as an APK rather than through Google Play, declaring `BIND_ACCESSIBILITY_SERVICE` triggers Google Play Protect's Enhanced Fraud Protection warning on sideloaded installs (which checks for `BIND_ACCESSIBILITY_SERVICE`, `BIND_NOTIFICATION_LISTENER_SERVICE`, `READ_SMS`, and `RECEIVE_SMS` on non-Play installs). BridgeLink retains this service solely because Android offers no unprivileged alternative for remote gesture injection. Do not disable Google Play Protect; review source/checksums before installing any sideloaded software.
- **Android — Install Unknown Apps (`REQUEST_INSTALL_PACKAGES`):** Used only for optional, user-confirmed in-app updates after signing-certificate verification.
- **Android — Transitive Library Permissions (`WAKE_LOCK`, `RECEIVE_BOOT_COMPLETED`):** Merged automatically by AndroidX WorkManager (`androidx.work:work-runtime-ktx`) for periodic update checks. `WAKE_LOCK` and `WifiLock` are also used in a strictly scoped, reference-counted manner solely during active file transfers and screen sharing (never held while idle).

## Reporting a Security Issue
Please do **not** post vulnerability details publicly. Contact the publisher privately with the affected platform, reproduction steps, and potential impact.
