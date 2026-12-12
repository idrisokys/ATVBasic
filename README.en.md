# ATV Basic

**English** · [Türkçe](README.md) · Ecosystem: [docs/ECOSYSTEM.md](docs/ECOSYSTEM.md)

```
appops set io.github.idrisokys.atvbasic MANAGE_EXTERNAL_STORAGE allow
appops set io.github.idrisokys.atvbasic SYSTEM_ALERT_WINDOW allow
```

A plain, light and fast home screen (launcher) for Android TV. Nothing unnecessary: wallpaper, clock, date and your favourite apps.

The UI is in English by default and in Turkish on devices set to Turkish (`res/values` = English, `res/values-tr` = Turkish; only `tr` and `en` are packaged).

## Features

### 🏠 Minimal home screen
- Full-screen wallpaper
- Clock and date
- Your 6 favourite apps ready in one row at the bottom

### 📱 All apps
- Press **Down** on one of the bottom apps to open the full app list
- Close the list with **Up** on the first row, or **Back**

### ⭐ Favourite apps (dock)
- Add, replace or remove apps in the bottom row
- Open the options with the remote's **Menu** key or a long press
- The same menu lets you view app info or uninstall the app

### 🖼️ Wallpapers
- Pictures arrive automatically from the internet (nature landscapes; if Wallhaven is unreachable a backup source is used automatically)
- The **Next picture** button switches to a new one at any time
- Long-press the same button to start a **slideshow**; the picture changes every 60 seconds (long-press again to stop)
- To save a picture you like, long-press the **Settings** icon; it is saved to Downloads
- From your phone or a browser you can set any picture as wallpaper with **Share → "Set as wallpaper"**

### 📡 Sharing
- Press the **share** icon next to Settings: sharing turns on and the icon turns sky blue
- Press it again to turn sharing off
- While on, QuickShare devices on the same network (Android, Mac) can send files to this device; incoming files are saved straight to **Downloads** (if the TV has no permission screen: `adb shell appops set io.github.idrisokys.atvbasic MANAGE_EXTERNAL_STORAGE allow`) (Android 11+ needs "All files access"; it is requested on first launch after installing)
- There is no other screen, button or device list
- **Picking and sending files:** the fixed **6th dock icon (Files)** opens the launcher's own file manager. It starts in **Downloads**, newest files first. Press **Left** on a file for an **Open / Send** menu: *Open* opens the file with the default app, *Send* sends the selected files (or that file if nothing is selected) to devices with sharing on. OK selects/marks a file
- **Sending files:** in the file manager select one or more files → **Share → "Send to open devices"**. Files go automatically to all devices on the same network that currently have sharing on (there is no device picker); the result appears as a brief message and a notification

### 📦 Installing APKs
- In the file manager (6th icon) go to an `.apk`, press **Left** → **Open**: the system package installer opens
- The first time, Android opens the "Install unknown apps" screen; allow ATV Basic, press **Back** to return and **Open** again
- If the permission screen is missing on the TV: `adb shell appops set io.github.idrisokys.atvbasic REQUEST_INSTALL_PACKAGES allow`

### ⚙️ Settings
- Pressing the Settings icon opens the device's system settings directly

### 😌 Easy on the eyes
- After a while without input the menus hide by themselves, leaving only the wallpaper
- Any key press brings them back

### 🔋 Light
- Uses little memory, no background load
- The list updates itself when you install or remove apps

### 🎮 Remote and touch friendly
- Comfortable with a remote
- Also works on touchscreen devices

## Installation
1. Download `ATV-Basic.apk` from [Releases / Actions](../../actions)
2. Install it on the device
3. Press Home and answer **Yes** to "Make ATV Basic the default launcher?"

## Development

| Component | Version |
| --- | --- |
| Language | Kotlin (AGP 9 built-in Kotlin support) |
| Android Gradle Plugin | 9.5.1 |
| Gradle | 9.6.0 |
| JDK | 17 |
| compileSdk / targetSdk | 37 (Android 17) |
| minSdk | 26 (Android 8.0) |

There are no third-party libraries on the Kotlin side; only the Android framework and the Kotlin standard library. Everything except the UI is written in Rust (see below).

### Rust native library (`native/` → `libatvnative.so`)

The UI (home screen, icons, dock, menus) stays in Kotlin; the rest of the logic moved to Rust. **There is no fallback Kotlin code**: if the library fails to load the launcher still opens, but sharing and wallpaper features do not work (`Native.ok == false`).

| Area | Rust | What stays in Kotlin (only what needs Android APIs) |
| --- | --- | --- |
| Receiving server | `qshare_core::share::server` (HTTP, `.part` → rename, name sanitizing, `name_1.ext`) | `ShareService`: mDNS announcement (NsdManager), notification, Wi-Fi/CPU lock, MediaStore (Android 10) |
| Sending | `sender.rs` + `qshare_core::share::client` (thread per device, `pread` from an open file descriptor) | `ShareSendService`: device discovery (NsdManager), `content://` → descriptor, notification |
| File picker | `files.rs` (listing, path resolution that blocks escaping the root) | `FilePickActivity` UI, `OpenProvider` |
| Wallpaper | `wallpaper.rs` + `json.rs` (search response parsing, address pool, scaling, JPEG writing) | HTTPS transfer (Rust std has no TLS), `WallpaperManager`, MediaStore |

**Sharing with MyL:** the receiving/sending code is the same `qshare_core` crate as MyL and Plan (macOS) (the `qshare_core/` folder is a copy of the one in the MyL repo). The wire format (`POST /u`, `X-Name`, `Content-Length`) and the mDNS record (`_qshare._tcp.`, `n` / `i` attributes) are identical; ATV Basic and MyL send and receive files from each other. MyL's Link/Download sync is disabled on ATV Basic (the server answers those endpoints with 500). If a file with the same name arrives it is not overwritten; it is saved as `name_1.ext`, as in MyL.

Build: `rustup target add aarch64-linux-android armv7-linux-androideabi`, `cargo install cargo-ndk --locked`, with `ANDROID_NDK_HOME` set; the `buildRust` task inside `gradle assembleRelease` produces the `.so` files (arm64-v8a + armeabi-v7a). In CI (`CI=true`) the build stops if cargo-ndk is missing.
Tests: `cd qshare_core && cargo test --release` and `cd native && cargo test --release`.

To build locally: run `gradle wrapper --gradle-version 9.6.0` once, then use `./gradlew assembleRelease` (or open the project in Android Studio).

### Fixed signing (so updates install over the old version)
Without a key every build is signed with a different debug key and a new APK cannot be installed over the old one (you must uninstall first). To avoid this, generate a key once and add these four secrets under GitHub **Settings → Secrets and variables → Actions**:

- `KEYSTORE_BASE64` (output of `base64 -w0 release.jks`)
- `KEYSTORE_PASSWORD`
- `KEY_ALIAS`
- `KEY_PASSWORD`

Locally, the `ATV_KEYSTORE_FILE`, `ATV_KEYSTORE_PASSWORD`, `ATV_KEY_ALIAS`, `ATV_KEY_PASSWORD` environment variables do the same.
