# BridgeLink Privacy Policy

**Effective date:** 2026-12-30  
**Applies to:** BridgeLink Android (`com.devlink.android`) and BridgeLink macOS (`com.devlink.macos`)

BridgeLink is a local-first tool for connecting your Android phone and Mac over your local Wi-Fi network. BridgeLink does not require user accounts or developer-operated cloud servers.

## 1. Data Processed Between Your Paired Devices

When you pair and use BridgeLink, the following data is transmitted directly over your local Wi-Fi network between your paired devices using **TLS 1.2–1.3** (explicitly enforced on macOS; Android relies on API 29+ default TLS protocols via `SSLContext.getInstance("TLS")`) with pinned X.509 certificate fingerprints. First-time pairing temporarily allows an unpinned peer during the active pairing window.

- **Device pairing metadata:** Device name, device ID, local IP/port, and public certificate fingerprint. Pairing uses a single-use QR token (`120s` expiry) or manual IP pairing with explicit confirmation (Android's current manual-pairing UI sends host and port and relies on Mac-side approval rather than requiring a 6-digit code).
  - **Android key storage:** Device identity private keys are generated and stored in `AndroidKeyStore`.
  - **macOS key storage:** macOS generates a new RSA-2048 private key directly in the **login Keychain** (label `com.devlink.mac.identity`) using Apple's Security framework (`SecKeyCreateRandomKey`), marked permanent in the Keychain. The self-signed X.509 v3 certificate is constructed in memory and imported into the Keychain. Private-key material is not exported to temporary files during identity generation, and OpenSSL is not invoked. If certificate generation or import fails, only the newly generated key is rolled back without deleting any existing identity. Existing identities are reused on subsequent launches. (BridgeLink macOS does not use the Secure Enclave for this identity.)
- **Clipboard content:** Text and supported images (PNG; TIFF converted to PNG on macOS, up to 10 MB) are synced between paired devices when clipboard sync is enabled (enabled by default on both platforms; confirmation prompt on Android defaults to on).
  - **Sensitive item filtering:** Android skips items flagged with `EXTRA_IS_SENSITIVE`; macOS skips concealed/transient password-manager pasteboard types.
  - **Caching:** Android writes received clipboard PNG images to app cache (`cache/clipboard/<clipId>.png`); automatic post-use deletion of those cached image files is not verified. macOS keeps up to 12 lazy-pull clipboard payloads in memory only.
- **Files:** Files you explicitly select to send are transferred directly to the paired device and saved locally (`Download/BridgeLink` on Android, or a user-selected folder / app-specific fallback; `~/Downloads/BridgeLink` on macOS).
  - **Android staging:** Temporary `.part` and `.part.meta` files are stored in app cache (`cache/devlink_transfers/`) during active transfers and deleted on completion, cancellation, size mismatch, or SHA-256 mismatch.
  - **macOS staging:** Hidden `.{transferId}_{index}.part` files are staged directly inside `~/Downloads/BridgeLink/` without `.part.meta` sidecar files. On verified completion, the `.part` file is moved to its final filename. Cleanup of macOS `.part` files across all cancellation, error, or crash paths is not guaranteed.
- **Screen sharing:** Video only (scaled JPEG frames) is streamed directly between your paired devices while an active session is running (`MediaProjection` on Android; Screen Recording on macOS). Audio streaming is not currently implemented. BridgeLink does not store screen frames to disk or upload them to any developer-operated server.
- **Remote control commands:**
  - **Mac → Android:** Normalized touch coordinates (`tap`, `long_press`, `down`, `move`, `up`, `swipe`, `scroll`) and navigation actions (`Back`, `Home`, `Recents`, `Notifications`) during an active screen share session.
  - **Android → Mac:** Normalized mouse events (`move`, `down`, `tap`, `up`), scroll deltas, and Unicode `key` text events injected via `CGEvent` when macOS Accessibility permission is granted.

## 2. Outbound Internet Communication

Neither BridgeLink Android nor BridgeLink macOS is strictly offline/LAN-only. Both platforms check **GitHub Releases** over HTTPS approximately every 6 hours and on app launch (or when you manually select **Check for Updates**). The **Auto-Update** toggle controls automatic **downloading** of verified updates, not update checking itself.

- **Primary hosts contacted:** `api.github.com`, `github.com`, `objects.githubusercontent.com`, and `release-assets.githubusercontent.com`. Because Android's metadata request uses default `HttpURLConnection` redirect handling (see below), this list is **not** guaranteed to be exhaustive for every possible redirect destination on Android.
- **Redirect behavior:** Download requests on both platforms allow up to 5 HTTPS redirects restricted to the download host allowlist (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`). Android's release metadata request (`fetchReleasesJson`) uses default `HttpURLConnection` redirect handling without that explicit host allowlist; macOS restricts API metadata redirects strictly to `api.github.com` over HTTPS port 443.
- **Data sent:** Standard HTTP request metadata including `Accept: application/vnd.github+json`, `User-Agent: BridgeLink-Android/<version>` (Android) or `User-Agent: BridgeLink-macOS/<version>` (macOS), and your IP address as seen by GitHub. macOS uses `URLSessionConfiguration.ephemeral`.
- No pairing keys, clipboard items, files, or screen content are sent to GitHub.

## 3. Third-Party Dependencies & Diagnostic Logging

- **QR Code Scanning (Android):** BridgeLink Android uses Google ML Kit Barcode Scanning (`com.google.mlkit:barcode-scanning:17.3.0`) and AndroidX CameraX (`1.4.1`) to scan pairing QR codes. Barcode detection runs on-device, though Google ML Kit libraries may collect limited SDK-level diagnostic or usage telemetry governed by Google's ML Kit terms and privacy documentation. Because of this dependency (and because neither platform has been packet-audited at runtime for this document), BridgeLink does **not** claim "zero telemetry" or "zero data collection."
- **macOS Dependencies:** `Package.swift` declares no third-party Swift packages and links only Apple system frameworks (Foundation, AppKit, SwiftUI, Network, CryptoKit, Security, ApplicationServices, CoreGraphics, SystemConfiguration, Combine).
- **Local Diagnostics:** Runtime logs (such as `[TX_PERF]`, `[CLIP_TRACE]`, and `[CONN_TRACE]`) record operational metadata including byte sizes, timings, status codes, `clipId`, `transferId`, and 8-character SHA-256 or certificate-fingerprint prefixes. On macOS, `NSLog` / `os.Logger` also record peer device names, `deviceId`, IP:port endpoints, and full local file paths when a file fails to open. The audited BridgeLink log statements do not print clipboard contents, passwords, OTPs, or private keys; however, this policy does not guarantee the absence of sensitive data in all underlying OS or third-party SDK logs.

## 4. Permissions & Optional Features

### Android

- **Accessibility Service (`BIND_ACCESSIBILITY_SERVICE` — Optional):**  
  Used **only** to execute touch gestures (`tap`, `long-press`, `drag`, `swipe/scroll`) and system navigation actions (`Back`, `Home`, `Recents`, `Notifications`) from your paired Mac during an active screen share session.
  - `canRetrieveWindowContent` is set to **`false`**.
  - `isAccessibilityTool` is **not set** (defaults to `false`).
  - No accessibility events are processed (`onAccessibilityEvent` is a no-op).
  - QR pairing, file transfer, clipboard sync, and **View-Only** screen sharing work without enabling Accessibility.
  - You can revoke this anytime in **Android Settings → Accessibility → BridgeLink Remote Control**.
- **Camera (`CAMERA` — Optional):** Used only to scan the pairing QR code. Manual IP pairing works without Camera permission.
- **Screen Capture (`FOREGROUND_SERVICE_MEDIA_PROJECTION` — Optional):** Used only when you start a screen share session and approve Android's system consent prompt.
- **Install Unknown Apps (`REQUEST_INSTALL_PACKAGES` — Optional):** Used only to launch Android's system package installer for user-confirmed BridgeLink updates downloaded from official GitHub Releases and verified against the installed package ID, newer `versionCode`, and signing certificate.
- **Other standard permissions:** Android also declares `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`, `CHANGE_WIFI_MULTICAST_STATE`, `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_CONNECTED_DEVICE`, and `POST_NOTIFICATIONS` (optional runtime notification permission on Android 13+) for local networking, background connectivity, and transfer/status notifications.

### macOS

- **Screen Recording (Optional):** Required only when you share your Mac screen to your paired Android device. File transfer, clipboard sync, and viewing your Android screen work without Screen Recording permission.
- **Accessibility (Optional):** Required only to allow your paired Android device to inject remote mouse, scroll, and keyboard events on your Mac via `CGEvent`. View-only sharing, file transfer, and clipboard sync work without macOS Accessibility permission.

## 5. Data Retention & Control

- Your paired data, files, and settings remain on your devices unless you explicitly transfer them to your paired peer.
  - **Android backups:** `android:allowBackup="false"` is set to prevent app data backups.
  - **macOS backups:** `~/Library/Application Support/DevLink/` has no explicit Time Machine exclusion, so `trusted_peers.json` and `device_identity.json` may be included in local backups.
- You can remove a paired device anytime via **Forget** in Settings. (Forgetting a peer removes that peer's trust entry; it does not delete this device's own local identity keypair.)
- **Android uninstall:** Uninstalling BridgeLink removes its internal app data (`devlink_identity_prefs`, `bridgelink_notification_controls`, downloaded update APKs in `files/updates/`), app cache (`cache/devlink_transfers/`, `cache/clipboard/`), and app-bound Android Keystore identity entries. Completed files already saved in public `Download/BridgeLink` remain until you delete them.
- **macOS uninstall:** Dragging `BridgeLink.app` to Trash does **not** remove:
  - Login Keychain credentials/identity (`com.devlink.mac.identity`)
  - `~/Library/Application Support/DevLink/` (`trusted_peers.json`, `device_identity.json`)
  - `~/Library/Application Support/BridgeLink/Updates/` (downloaded update DMGs)
  - `UserDefaults` preferences (`com.devlink.macos`)
  - Completed files or any remaining `.part` staging files in `~/Downloads/BridgeLink/`  
  Remove those items manually (including deleting `com.devlink.mac.identity` entries in Keychain Access) if you want a complete wipe.

## 6. Contact

For privacy or security questions, check `SECURITY.md` and the public repository's GitHub Security Advisories page (`https://github.com/saklaintanweer07/BridgeLink/security/advisories`). Note: while the advisories page is publicly accessible (`HTTP 200`, no published advisories), whether GitHub **Private Vulnerability Reporting** is enabled could not be verified without authentication, and no separate direct contact address is listed in `SECURITY.md`.
