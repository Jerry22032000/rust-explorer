## Rust Explorer v5.10.0

A fast, Material You Android file explorer combining local root/non-root file management, USB/OTG external SSD access (via direct mount or SAF), offline Wi-Fi LAN file sharing & streaming, built-in media players, and an integrated terminal—built with a lightweight footprint and zero bloat.

> **Closed-Source Binary Release:** This release distributes only the signed Android APK (`RustExplorer.apk` inside `RustExplorer-Android-APK.zip`).

---

### Build & Package Info
- **App Name:** Rust Explorer
- **Package ID:** `com.example.rootexplorer`
- **Version:** `5.10.0` (`versionCode: 55`)
- **Min / Target SDK:** Android 8.0 (`API 26`) / Android 14 (`API 34`)
- **Signing:** Permanent release keystore (`APK Signature Scheme v2` & `v3` verified) — installs directly over previous releases without uninstalling
- **APK Size:** ~1.31 MB (`1,308,909` bytes) | **Zip Size:** ~619 KB (`619,205` bytes)
- **Architecture:** Universal Java/DEX + optional USB Host (`android.hardware.usb.host`, `required="false"`)
- **Backup Policy:** `android:allowBackup="false"` | **Heap:** `largeHeap="true"` | **PiP:** Enabled

---

### Core Features
- **File & Storage Management**
  - Dual-mode browsing: works on both **Standard (non-root)** and **Rooted** devices
  - Auto-showing / auto-hiding **External Storage** entry directly beneath **Internal Storage** when USB-C SSDs / OTG drives are connected (supports both direct mount and Android **SAF `DocumentsContract`** fallback)
  - **Windows-style expandable folder trees (`›` / `⌄`)** under `Internal Storage` and `External Storage` (up to depth 4, supporting both direct and SAF directories)
  - **Cross-storage Drag & Drop** onto sidebar folder nodes (copies across Internal ↔ External; moves within the same drive)
  - **Multi-file selection** with darker Material You active highlight and top bulk action bar (**`Delete`** first in red, **`Rename`**, Copy, Cut/Move, etc.)
  - **Safe Delete Rules:** Internal Storage deletes (files & folders) move to `.RustExplorerTrash` (with Restore & Empty Trash); External Storage & Trash deletes are immediate and permanent
  - **Starred** favorites and **List / Grid** view toggle with matching **date & time** timestamps and unified `⋮` dark/tonal Material You dropdown menus on both views (no duplicate items in `More options…`)
  - **Tap the `Rust Explorer` logo** to hide/unhide the **Locations** sidebar on any screen size (including portrait phones)
  - **Built-in `?` Guide button** (next to the bottom-left **Settings** button) with a 2-column, 9-tab Locations-style index (`Overview`, `Navigation`, `Files & Trash`, `SSD & LAN`, `Media`, `Terminal`, `Settings`, `Permissions`, `About`) and visual UI reference cards
- **Offline Device Connect & LAN Sharing**
  - Zero-PIN **`AUTO`** pairing mode by default (constant-time `MessageDigest.isEqual()` verification when a custom PIN is configured)
  - Cross-device browsing, streaming, and direct uploads to a connected peer's Internal Storage or External SSD (`/ext/` & `/ext/saf/`)
  - Recursive folder uploads & **`Send Here (Paste N)` / `Send Here (Move N)`** inside the peer browser
  - Received files outside `/ext/` automatically save to `/storage/emulated/0/Download/` and trigger `MediaScannerConnection.scanFile()`
  - **5-second automatic Clipboard Sync** between connected devices
- **Built-in Media & Developer Tools**
  - **Internal Photo Viewer** works seamlessly for both **Internal Storage** and **External Storage (SAF)** without forcing an external app chooser
  - **Material 3 Music Player** (`MusicPlaybackService` foreground playback)
  - **Video Player** with Picture-in-Picture (PiP) and resume support
  - **Top-right CMD / Terminal** with `adb` / `fastboot` `PATH`, `.sh` script runner, and `.exe` header inspector
- **UI & Theming**
  - Material You Dynamic Colors (Android 12+) plus dark/light themes
  - Unified rounded Material You dialogs across every popup, in-app back gesture support, and `SEND` / `SEND_MULTIPLE` share-sheet targets

---

### Security & Hardening
- **24 canonical path traversal guards** (`getCanonicalPath()` / prefix verification)
- **Windows reserved filename sanitization** (`CON`, `PRN`, `AUX`, `NUL`, `COM1–9`, `LPT1–9`) and trailing dot/space stripping in `LanShareServer`
- **Android 13/14+ broadcast isolation** (`Context.RECEIVER_NOT_EXPORTED` on storage receivers)
- **Constant-time PIN comparison** (`MessageDigest.isEqual`)
- **Minimal exported surface:** Only `MainActivity` is `android:exported="true"`; `LanShareService`, `MusicPlaybackService`, and `SharedFileProvider` are `android:exported="false"`
- **Scoped file sharing** via `SharedFileProvider` (`com.example.rootexplorer.files`, `grantUriPermissions="true"`)

---

### Permissions Explained
| Permission | Why It's Needed |
| --- | --- |
| `MANAGE_EXTERNAL_STORAGE` | Full file browsing, copy/move/delete, and trash management across Internal Storage |
| `READ_EXTERNAL_STORAGE` (≤ API 32) / `WRITE_EXTERNAL_STORAGE` (≤ API 29) | Legacy storage access on Android 8–12 |
| `READ_MEDIA_IMAGES` / `READ_MEDIA_VIDEO` / `READ_MEDIA_AUDIO` | Built-in Photo Viewer, Video Player, and Music Player on Android 13+ |
| `INTERNET` / `ACCESS_WIFI_STATE` / `CHANGE_WIFI_MULTICAST_STATE` | Local Wi-Fi LAN discovery, Device Connect, streaming, and clipboard sync |
| `FOREGROUND_SERVICE`, `_DATA_SYNC`, `_MEDIA_PLAYBACK` | Keeps LAN transfers and music playback running reliably in the background |
| `POST_NOTIFICATIONS` | Transfer progress and media playback controls (Android 13+) |
| `WAKE_LOCK` / `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Prevents large SSD/LAN transfers from stalling when the screen sleeps |
| `REQUEST_INSTALL_PACKAGES` | Lets you install `.apk` files directly from inside Rust Explorer |
| `usb.host` (optional feature) | Detects connected USB-C SSDs and OTG drives automatically |
