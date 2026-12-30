# BridgeLink User Guide (v1.0.7)

BridgeLink is a local-first, mutual-TLS encrypted companion app that connects your **Mac (Apple Silicon)** and **Android phone** over your local Wi-Fi network without cloud servers or accounts.

---

## 1. Installing BridgeLink on Mac

1. Download `BridgeLink-v1.0.7-macos-arm64.dmg` from `downloads/macos/`.
2. *(Recommended)* Verify its SHA-256 checksum against `downloads/SHA256SUMS.txt`:
   ```bash
   cd downloads && shasum -a 256 -c SHA256SUMS.txt
   ```
3. Open the `.dmg` and drag **BridgeLink.app** into **Applications**.
4. Because this release is **ad-hoc signed and not Apple-notarized**, on first launch right-click **BridgeLink.app** → **Open** → **Open** (or use **System Settings → Privacy & Security → Open Anyway**).
5. When prompted, allow **Local Network** access and **Application Firewall** incoming connections so your Android phone can reach your Mac on TCP port `53317`.

## 2. Installing BridgeLink on Android

1. Download `BridgeLink-v1.0.7-android.apk` from `downloads/android/` onto your Android phone (Android 10+ / API 29+).
2. Open the APK and allow **Install unknown apps** for your browser or file manager if prompted.
3. Launch **BridgeLink**.

> **Note for debug-build users:** Official releases are signed with BridgeLink's permanent release key. If you previously installed an older debug-signed build, Android will not allow an in-place upgrade over a different signature; you would need to uninstall the debug build first (which clears app data and requires re-pairing).

## 3. Pairing Devices Using QR

1. Make sure both your Mac and Android phone are on the **same local Wi-Fi network** (no AP/client isolation).
2. On Mac, open **BridgeLink** and click **Connect Device** (or **Pair New Device**) to display the 120-second QR code.
3. On Android, open **BridgeLink**, tap **Scan QR Code**, and hold the QR code steady inside the frame until recognized.
4. Both devices authenticate over **TLS 1.2–1.3 mutual authentication**, exchange `HELLO` + `PAIR_REQUEST` / `PAIR_ACCEPT`, and transition to **Connected**.

## 4. Approving a New or Changed Device Certificate

BridgeLink pins each paired device's TLS certificate SHA-256 fingerprint. If a device's certificate legitimately changes (for example, after reinstalling or rebuilding):

- **On Mac:** A **"Certificate Changed"** alert appears showing the old and new fingerprint prefixes. Click **Trust New Certificate** only if you initiated the reinstall/update; otherwise click **Cancel**.
- **On Android:** A **"Certificate Changed"** dialog appears. Tap **Trust New Certificate** only if you initiated the change on your Mac.

## 5. How to Enable Accessibility for Phone Control

Want to control your Android phone directly from your Mac? BridgeLink needs Accessibility permission to perform remote actions such as tapping, scrolling and typing.

### Step 1: Open Android Settings
Open the Settings application on your Android phone (or tap **Open Accessibility** inside BridgeLink).

### Step 2: Find Accessibility
Navigate to:

**Settings → Accessibility → Downloaded apps / Installed apps**

The exact menu name may vary depending on your Android version.

### Step 3: Find BridgeLink
Look for **BridgeLink** in the list of installed Accessibility services.

### Step 4: Enable the service
Open BridgeLink and switch on its Accessibility Service.

### Step 5: Approve the confirmation
Android will display a security confirmation explaining what the service can access.

Read the message carefully and approve it if you want to use BridgeLink's phone-control functionality.

If Android displays an additional restricted-settings warning (Android 13+ / OxygenOS sideloaded APKs), tap **Open App Info** in BridgeLink → **⋮** (top right) → **Allow restricted settings**, then return to Accessibility.

### Step 6: Return to BridgeLink
Go back to BridgeLink. The application will automatically check whether Accessibility permission is enabled.

Once enabled, you can use your Mac to interact with your Android phone.

**Important:** Accessibility permission is only required for remote phone-control functionality. QR pairing, screen viewing, clipboard synchronization and file transfer do not require this permission.

You can disable the Accessibility Service anytime from Android Settings.

## 6. Using Clipboard Synchronization

- **Mac → Android:** Copy text or an image on your Mac; it syncs automatically to Android when connected.
- **Android → Mac:** Copy text while BridgeLink is open on Android, switch back to BridgeLink, or tap **Send to Mac** from the persistent BridgeLink shade notification / in-app **Send Clipboard** (Android 10+ restricts background apps from reading the clipboard). Large text (> 64 KiB) is automatically fetched and written to the Mac pasteboard.

## 7. Updating BridgeLink

- **Android:** Checks GitHub Releases periodically for newer stable, release-signed APK assets, verifies package ID and signing certificate, and hands off to Android's system installer for confirmation.
- **macOS:** Checks GitHub Releases periodically for newer stable, architecture-compatible DMGs. While macOS builds remain ad-hoc signed without an Apple Developer ID, automatic in-app installation is disabled; click **Download from GitHub** in Settings → Updates to download manually, verify the SHA-256 checksum, quit BridgeLink (`⌘Q`), drag **BridgeLink.app** into **Applications** (**Replace**), and reopen BridgeLink. Your paired devices and Keychain identity stay intact.

## 8. Reconnecting Trusted Devices

- Once paired, both devices automatically discover each other over mDNS (`_devlink._tcp`) and reconnect using their pinned TLS certificates when both apps are open on the same Wi-Fi.
- You can also tap **Reconnect** in either app.

## 9. Troubleshooting

- **Can't connect over Wi-Fi:** Check **System Settings → Network → Firewall → Options** on Mac and ensure **BridgeLink** allows incoming connections; confirm both devices are on the same Wi-Fi subnet and not on a guest/isolated network.
- **Accessibility shows "Paused after app update":** Open Android Accessibility Settings and toggle **BridgeLink Remote Control** **Off → On**.
- **macOS Screen Recording / Accessibility reset after an ad-hoc Mac update:** Re-toggle BridgeLink in **System Settings → Privacy & Security → Screen Recording / Accessibility**.
