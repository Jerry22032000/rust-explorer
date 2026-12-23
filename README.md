# Rust Explorer

Fast, private, cross-platform LAN file sharing, **zero-download live video & photo streaming**, and built-in document viewing for **Android, iOS, iPadOS, Windows, macOS, and Linux**.

## Features

### 100% Offline Over Wi-Fi & Mobile Hotspot
- Works completely **without an internet connection**, mobile data, cables, accounts, or cloud servers.
- Connect two devices on the **same Wi-Fi network**—or turn on a **phone mobile hotspot** (even with mobile data turned off)—and Rust Explorer discovers nearby devices automatically using local `UDP 8081` broadcasts with a fast subnet fallback.
- **No IP typing required:** Tap **Scan Nearby Devices**, pick the device name, and both sides connect **automatically in both directions** so each device appears directly as a browsable folder on the other.

### Zero-Download Live Video, Photo & Audio Streaming
- Watch full-length movies, 4K clips, and high-resolution photos straight from another device **without saving them to your storage**—ideal for phones and tablets with limited space.
- Powered by **`HTTP 206 Partial Content` Range streaming**, so you can jump to any timestamp in large videos immediately instead of waiting for the file to download.
- Includes a borderless full-screen **Photo Viewer** and **Video Player**, plus a one-tap **Open in VLC / External Player** option on Android so you can stream in VLC, MX Player, Google Photos, or any media player you prefer.

### High-Speed 5 GB+ File Transfers (Both Ways)
- Transfer single files, documents, APKs, photos, or **5 GB+ movies** directly device-to-device using `256 KB` streaming buffers and unlimited transfer timeouts so large files never stop midway.
- Live **percentage (`%`) progress notification** on Android keeps you updated in real time.
- **Background persistence:** A foreground service with `WakeLock` and `WifiLock` keeps transfers and connections alive even when you switch apps or lock the screen.
- **Instant gallery & Files visibility:** On Android, received and downloaded files save straight to `/storage/emulated/0/Download/` and trigger `MediaScannerConnection` so they appear immediately in **Files by Google** and **Gallery**.

### Built-In System Share Sheet (Android)
- Registered directly in Android's native **Share Sheet** (`ACTION_SEND` and `ACTION_SEND_MULTIPLE`).
- Share one or multiple photos, videos, PDFs, or any file from **Gallery**, **Google Photos**, **Files by Google**, or any app directly to **Rust Explorer**—then send straight to your connected device or scan for a nearby one.

### Privacy & Hidden Vault
- Hide sensitive photos, videos, or folders inside the **Hidden Vault** with one long press.
- Protected **server-side**: hidden items never show up in remote directory listings and return **`403 Forbidden`** if requested through streaming, download, or browser endpoints.

### Native APK Installer & Document Viewer
- **APK Installer (Android):** Tap any `.apk` file to launch Android's native package installer directly (with automatic fallback to the unknown-apps permission toggle).
- **PDF & Office Document Viewer:** Built-in `PdfRenderer` viewer for `.pdf` files plus seamless handoff via Android's native viewer chooser for `.doc`/`.docx`, `.xls`/`.xlsx`, `.ppt`/`.pptx`, `.odt`, `.rtf`, `.csv`, and `.epub`.

### Cross-Platform & Unified Design
- **Android, Windows & Linux interoperability:** Android (`RootExplorer.apk`), Windows (`RustExplorer.exe`), and Linux (`rust-explorer-linux-x86_64`) speak the exact same LAN protocol (`UDP 8081` + `HTTP 8080`)—share and stream seamlessly in any direction.
- **6 UI Color Themes:** Light Blue, Dark Blue, AMOLED Pure Black, Midnight Purple, Emerald Forest, and Sunset Amber, applied consistently across screens, bottom-right **Settings Gear** sheets, and long-press menus.
- **Broad Android OEM Optimization:** Built with `largeHeap` and memory-safe image downsampling for 50MP/200MP cameras across Samsung, Oppo, OnePlus, Realme, Xiaomi, Vivo/iQOO, and Pixel devices (Android 8–15).
- **Root & Non-Root Ready (Android):** Works seamlessly as a standard file explorer on unrooted phones while offering optional root (`su`) browsing for system/root paths via the compiled Rust backend.


## Permissions & Why They Are Needed

Rust Explorer requests only the permissions required for file browsing, background LAN transfers, live media streaming, and native document/APK handling. Every permission stays strictly on your device.

### Android (`RootExplorer.apk`)
| Permission | Purpose |
| :--- | :--- |
| `INTERNET` | Runs the local LAN server (`TCP 8080`) and connects directly to paired devices on your Wi-Fi or hotspot. |
| `ACCESS_WIFI_STATE` | Identifies your local Wi-Fi or hotspot IP address (and skips mobile data IPs). |
| `CHANGE_WIFI_MULTICAST_STATE` | Enables reliable automatic device discovery (`UDP 8081`) across different routers and hotspots. |
| `WAKE_LOCK` | Prevents active 5 GB+ file transfers from pausing when the screen turns off. |
| `FOREGROUND_SERVICE` / `FOREGROUND_SERVICE_DATA_SYNC` | Keeps connections alive in the background when you switch apps or lock the screen. |
| `POST_NOTIFICATIONS` | Displays the ongoing connection indicator and live `%` transfer progress notification. |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Prevents aggressive OEM battery savers (Samsung, Oppo, OnePlus, Realme, Xiaomi, Vivo) from killing background transfers. |
| `REQUEST_INSTALL_PACKAGES` | Allows tapping an `.apk` file inside Rust Explorer to launch Android's native app installer. |
| `READ_MEDIA_IMAGES` / `VIDEO` / `AUDIO` | Lets you browse, stream, and share photos, videos, and audio on Android 13+. |
| `READ_EXTERNAL_STORAGE` / `WRITE_EXTERNAL_STORAGE` | Legacy file access compatibility for Android 8–12 only. |

### Windows & Linux (`RustExplorer.exe` / `rust-explorer-linux-x86_64`)
- **No account, no admin install required** for normal use.
- **Firewall access (`TCP 8080` & `UDP 8081`):** Needed only on **private** local networks so phones/tablets can discover your PC and transfer/stream files. On Linux with UFW enabled, allow them with `sudo ufw allow 8080/tcp && sudo ufw allow 8081/udp`.

---

## Data Privacy & Security

- **Zero Cloud, Zero Servers, Zero Accounts:** Rust Explorer has no remote backend, no login, no ads, no analytics, and no telemetry. All discovery, browsing, streaming, and file transfers happen **directly between your devices** over your local Wi-Fi or hotspot.
- **No Data Collection:** Your filenames, photos, videos, documents, device names, and transfer logs are never uploaded to the internet or shared with any third party.
- **Hidden Vault Protection:** Files and folders added to the **Hidden Vault** are filtered out of directory listings and blocked server-side with **`403 Forbidden`** on streaming, download, and browser endpoints.
- **Path & File-Access Hardening:**
  - Canonical path checks block directory traversal (`../`) outside the shared root.
  - On Android, `SharedFileProvider` blocks access to private app storage (`/data/data/com.example.rootexplorer/` and `/data/user/0/com.example.rootexplorer/`, except `cache/` temp previews) and enforces read-only (`"r"`) mode.
  - Uploaded filenames are sanitized (stripping control characters, path separators, and leading dots) and validated against the destination folder before writing.
  - Web browser directory listings HTML-escape all names and URL-encode links to prevent XSS.
- **Local Network Transport Notice:** For maximum LAN speed and direct compatibility with VLC, browsers, and external media players, local device-to-device traffic uses unencrypted HTTP inside your local Wi-Fi or hotspot. **Only use Rust Explorer on trusted private networks**—never expose port `8080` to the public internet.
- **Temporary Cache Cleanup:** Files shared through Android's System Share Sheet (`ACTION_SEND` / `ACTION_SEND_MULTIPLE`) are staged briefly in the app cache during transfer and deleted automatically afterward.


- **Android (8–15, arm64-v8a):** `RootExplorer.apk`
- **Windows (10/11, x64):** `RustExplorer.exe`
- **Linux (x86_64):** `rust-explorer-linux-x86_64`

### Linux Quick Run
```bash
chmod +x rust-explorer-linux-x86_64 && ./rust-explorer-linux-x86_64


Optional Firewall Rule (If UFW Is Enabled) 

```bash
sudo ufw allow 8080/tcp && sudo ufw allow 8081/udp

