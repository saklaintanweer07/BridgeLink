# BridgeLink — Release Notes

## v1.0.5 (Build 12) — Android & macOS

BridgeLink **v1.0.5** is a cross-platform security and reliability release hardening both the Android and macOS updaters while keeping existing pairings, device identities, and local Wi-Fi connectivity compatible.

---

### macOS Changes (`v1.0.5`, Build `12`)
- **Strict HTTPS & Host Allowlisting:** Release metadata checks are restricted to `https://api.github.com/repos/saklaintanweer07/BridgeLink/releases`, and asset downloads are restricted to official GitHub HTTPS hosts (`github.com`, `objects.githubusercontent.com`, `release-assets.githubusercontent.com`) with no userinfo or non-443 ports.
- **Manual Redirect Validation:** Added a dedicated `URLSessionTaskDelegate` that validates every redirect hop (maximum 5), rejecting HTTP downgrades and untrusted hosts.
- **Exact Asset, Size & Architecture Validation:** Requires exact versioned DMG filenames (`BridgeLink-vX.Y.Z-macos-<arch>.dmg`), positive file size matching the downloaded byte count, and compatible architecture (`arm64` / `universal` on Apple Silicon; `lipo -archs` verification inside the mounted app).
- **Consistent Prerelease Filtering:** Aligned stable-release filtering with Android using word-boundary matching so prereleases (`beta`, `alpha`, `rc`, `dev`, including numeric suffixes) are rejected while legitimate titles containing words like "device" or "development" remain accepted.
- **Pagination & Validated Links:** Follows GitHub `Link: rel="next"` pagination (up to 5 pages) and validates all `html_url` release links against the official BridgeLink repository path.
- **Integrity & Trust Model (Fail Closed for Ad-Hoc Builds):** Verifies `SHA256SUMS.txt` when attached to a release, mounts DMGs read-only with `hdiutil` verification enabled, validates bundle ID, version, architecture, and `codesign --verify --deep --strict`. For Developer ID–signed installations, pins the exact Team ID. For ad-hoc-signed installations (no Team ID), automatic in-app installation is intentionally disabled so the app never silently trusts an unrelated ad-hoc DMG.
- **Concurrency & Version Fallback Fixes:** Added lock-protected updater state transitions and replaced the obsolete `1.0.2` / Build `9` fallback with `1.0.5` / Build `12`.

### Android Changes (`v1.0.5`, Build `12`)
- **Hardened Automatic Update Selection:** Matches only official versioned release APK assets (`BridgeLink-vX.Y.Z-android.apk`) over HTTPS from the official GitHub Releases path, with non-empty file size checks and no fallback to debug builds.
- **Stable Release Filtering Fix:** Word-boundary prerelease detection (`beta`, `alpha`, `rc`, `dev`, including numeric suffixes) prevents rejecting legitimate titles containing words like "device" or "development".
- **Explicit Version Code Guard:** Added `isNewerVersionCode` alongside existing package ID and signing-certificate verification.

---

### Verified Build Artifacts

#### Android
- **File:** `downloads/android/BridgeLink-v1.0.5-android.apk`
- **Package / Version:** `com.devlink.android` — `1.0.5` (`versionCode 12`, `minSdk 29`, `targetSdk 35`, `compileSdk 36`)
- **ABIs:** `arm64-v8a`, `armeabi-v7a`, `x86`, `x86_64` (non-debuggable release build)
- **Size:** `69,066,452` bytes (`69.1 MB`)
- **Signing:** APK Signature Scheme v2 (`RSA 4096-bit`)
- **Signer Certificate SHA-256:** `9D:79:C9:38:B4:6D:89:F1:E6:3D:C2:0C:E4:8D:B9:DE:47:0D:9D:BE:DE:63:E8:79:C9:2D:42:B8:BD:A6:70:73`
- **APK SHA-256:** `2d0fbf0d768b073832074c8b855b11634d9eacc5b6147bda8302a516d1af01cf`

#### macOS
- **File:** `downloads/macos/BridgeLink-v1.0.5-macos-arm64.dmg`
- **Bundle ID / Version:** `com.devlink.macos` — `1.0.5` (Build `12`, macOS `13.0+`)
- **Architecture:** Apple Silicon (`arm64`)
- **Size:** `2,615,294` bytes (`2.6 MB`)
- **Signing:** Ad-hoc signed (`TeamIdentifier=not set`), **not Apple-notarized**
- **DMG SHA-256:** `98d993c73c791f85c47b5ce1ddc061d0c92368a6905ae88dedd055da043ddf7b`

All checksums are listed in [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

---

### Compatibility & Upgrade Notes
- **Cross-Device Compatibility:** Compatible with existing paired v1.0.4 installations using the same TLS protocol and mDNS service (`_devlink._tcp`).
- **Android Key Rotation Note:** Android builds signed with BridgeLink's permanent release certificate preserve app data, permissions, and pairings across future release updates. Upgrading from an earlier debug-signed build requires a clean uninstall/reinstall due to Android's signature mismatch rule (which clears app data on Android).
- **macOS Signing & Gatekeeper:** Because no Apple Developer ID certificate is currently configured, the macOS v1.0.5 DMG is ad-hoc signed and not notarized. On first launch, right-click **BridgeLink.app** → **Open** → **Open** (or use **System Settings → Privacy & Security → Open Anyway**). Automatic in-app installation is disabled for ad-hoc builds.
- **macOS Permissions:** After replacing an ad-hoc build, macOS may require re-toggling **Screen Recording** and **Accessibility** in **System Settings → Privacy & Security**.
- **Verification Scope:** Automated unit tests, protocol conformance checks, signature checks, and DMG/APK integrity checks passed locally. No live upgrade install was performed on user devices.
- **Other Platforms:** Windows and iOS are not currently available.
