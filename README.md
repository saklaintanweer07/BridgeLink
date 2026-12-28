<p align="center">
  <img src="assets/banner.png" alt="BridgeLink — Local-First Encrypted Mac and Android Companion" width="100%" />
</p>

# BridgeLink

<p align="left">
  <img src="assets/logo.png" alt="BridgeLink Logo" width="56" align="right" />
</p>

**BridgeLink** connects your **Mac** and **Android phone** directly over your local Wi-Fi network with end-to-end encrypted communication — no cloud servers, no accounts, and no third-party relays.

This repository hosts official **BridgeLink v1.0.5 downloads, user documentation, and release notes**.

---

## Downloads (v1.0.5 · Build 12)

| Platform | Version | Package | Size | Status |
| :--- | :--- | :--- | :--- | :--- |
| **Android 10+ (API 29+)** | `v1.0.5` (Build 12) | [`downloads/android/BridgeLink-v1.0.5-android.apk`](downloads/android/BridgeLink-v1.0.5-android.apk) | `69.1 MB` (`69,066,452` bytes) | Release-signed (APK Signature Scheme v2) |
| **macOS 13+ (Apple Silicon)** | `v1.0.5` (Build 12) | [`downloads/macos/BridgeLink-v1.0.5-macos-arm64.dmg`](downloads/macos/BridgeLink-v1.0.5-macos-arm64.dmg) | `2.6 MB` (`2,615,294` bytes) | Ad-hoc signed, **not notarized** (see Gatekeeper note below) |

SHA-256 verification checksums for all downloads are published in [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).

```bash
cd downloads && shasum -a 256 -c SHA256SUMS.txt
```

> **Note on macOS signing:** The macOS v1.0.5 build is ad-hoc signed without an Apple Developer ID certificate and is not Apple-notarized. Verify the SHA-256 checksum after downloading. Automatic in-app installation is intentionally disabled for ad-hoc-signed macOS builds; updates are notified with a link to GitHub Releases for manual download and verification.

---

## System Requirements

- **macOS:** macOS **13.0 or later** (Apple Silicon `arm64`)
- **Android:** Android **10 or later** (API 29+)
- **Network:** Both devices connected to the **same local Wi-Fi network** without client/AP isolation (TCP port `53317`)

---

## Quick Start

### 1. macOS
1. Verify `BridgeLink-v1.0.5-macos-arm64.dmg` against [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).
2. Open the `.dmg` and drag **BridgeLink.app** into **Applications**.
3. On first launch, right-click **BridgeLink.app** → **Open** → **Open** (or use **System Settings → Privacy & Security → Open Anyway**) because this build is ad-hoc signed and not notarized.
4. Allow **Local Network** access (and incoming connections if macOS Firewall prompts).
5. Optional permissions: **Screen Recording** (for Mac screen sharing) and **Accessibility** (for remote input control).

### 2. Android
1. Verify `BridgeLink-v1.0.5-android.apk` against [`downloads/SHA256SUMS.txt`](downloads/SHA256SUMS.txt).
2. Install the APK on your Android phone (allow **Install unknown apps** if prompted).
3. Grant **Notifications** permission so ongoing connection and clipboard controls are available.
4. Optional — **Accessibility (Remote Control Only):** On Android 13+, open **BridgeLink → Screen → 1. Open App Info → ⋮ → Allow restricted settings**, then return and enable **BridgeLink Remote Control** in Accessibility.

### 3. Pair & Connect
1. Open **BridgeLink** on both devices on the same Wi-Fi network.
2. On Mac, click **Connect Device** to display a QR code (120-second expiry) or 6-digit fallback code.
3. On Android, tap **Scan QR Code** and point your camera at the Mac screen.
4. Once paired, both devices reconnect automatically using pinned certificates.

---

## Key Features

- **QR & 6-Digit Pairing** — One-time local pairing with no account sign-up.
- **Encrypted Auto-Reconnect** — Pinned X.509 certificates over TLS 1.2–1.3 with explicit warnings if a device's certificate ever changes.
- **File Transfer** — Resumable, chunked two-way transfers with SHA-256 verification and per-device trust settings.
- **Clipboard Sync** — Fast text sync (including large text) and Mac screenshots; use **Send to Mac** in the Android notification or **Send Clipboard** in-app.
- **Screen Sharing & Remote Control** — Share Android → Mac or a Mac screen/window → Android, with optional permission-gated remote control.
- **Hardened Update Checks** — Both platforms restrict checks to official GitHub HTTPS endpoints, validate exact versioned asset filenames, ignore prereleases reliably, and verify integrity before installation.

---

## Documentation

- [**User Guide**](docs/USER_GUIDE.md) — Step-by-step installation, pairing, Accessibility setup, clipboard sync, updates, and troubleshooting.
- [**Release Notes (v1.0.5)**](RELEASE_NOTES.md) — Changes across Android and macOS, verified build metadata, checksums, and limitations.
- [**Security & Privacy**](docs/SECURITY.md) — Local-first encryption model, update trust model, and OS permissions overview.
- [**Third-Party Notices**](THIRD_PARTY_NOTICES.md) — Attribution for third-party libraries and system frameworks.

---

## Troubleshooting

- **Devices can't discover each other:** Confirm both are on the same Wi-Fi SSID (not a guest/isolated network) and allow **BridgeLink** in **macOS System Settings → Network → Firewall**.
- **QR code expired:** Click **Refresh Code** on Mac or enter the 6-digit fallback code.
- **Android clipboard didn't sync in background:** Android 10+ restricts background clipboard reads. Tap **Send to Mac** in the BridgeLink notification or open the app and tap **Send Clipboard**.
- **macOS permissions reset after an update:** Re-toggle **BridgeLink** in **System Settings → Privacy & Security → Screen Recording / Accessibility**.

---

## License

© BridgeLink. All rights reserved. Proprietary binary distribution.
