# Plan · MyLauncher · ATV Basic — ecosystem

**English** · [Türkçe](ECOSYSTEM.tr.md)

Three small apps, one idea: **your own devices should talk to each other directly — no cloud, no account, no pairing screen.**
All three speak the same local-network protocol (*QuickShare*, implemented once in the Rust crate `qshare_core`), so anything on the same Wi-Fi that has sharing switched on shows up automatically.

![Architecture](architecture-en.png)

| App | Runs on | What it is |
|---|---|---|
| **Plan** | macOS 14.6+, Apple Silicon | Menu-bar search, quick note/link capture, a full "Notes" window, and Quick Share |
| **MyLauncher** (MyL) | Android 10+ (API 29), arm64-v8a | Phone launcher with a notes/links folder ("Notlarım"), gallery, files and Quick Share |
| **ATV Basic** | Android TV 8.0+ (API 26), arm64-v8a / armeabi-v7a | Minimal TV launcher: wallpaper, clock, 6 favourite apps, file manager and Quick Share |

## What can talk to what

| Pair | Send files | Notes / Link folder sync | Clipboard |
|---|:---:|:---:|:---:|
| **Plan ⇄ MyLauncher** | ✅ both ways | ✅ automatic, both ways | ✅ Mac → phone |
| **Plan ⇄ ATV Basic** | ✅ both ways | — | — |
| **MyLauncher ⇄ ATV Basic** | ✅ both ways | — (disabled on TV) | — |

### Plan ⇄ MyLauncher — the "full" pair
- **Auto-sync:** while Quick Share is on, Plan keeps `~/Link` identical to the phone's `Link` folder. It syncs ~2 s after a device appears, again if it reappears, and stays silent when nothing differs. On Android the scan runs when the service starts and whenever the network changes.
- **Three sync modes** (manual ⇄ button on the Mac): *this device wins*, *other device wins*, *make both the same*. Only the first two can delete.
- **Send files:** from Plan with **⌃⌥S** or Finder → Share → *Notlarım*; from MyLauncher with its Share popup. Folders are zipped on the way.
- **Clipboard:** while sharing is on, text/links copied on the Mac are placed on the phone's clipboard.

### Plan ⇄ ATV Basic and MyLauncher ⇄ ATV Basic — "send file" pairs
- The TV receives straight into **Downloads**; incoming files are never overwritten (`name_1.ext`).
- From the TV, pick one or more files in the built-in file manager (6th dock icon) → **Send**; they go to *every* device that currently has sharing on (there is no device picker on the TV by design).
- Note sync is intentionally **off** on ATV Basic: the server answers those endpoints with an error.

## Quick start
1. Put all devices on the **same Wi-Fi / LAN**.
2. Turn sharing **on** on each device:
   - Plan: antenna button in the menu-bar panel (or **⌃⌥P**) — the icon turns red when active.
   - MyLauncher: Quick Share toggle (service starts, device is announced).
   - ATV Basic: share icon next to Settings turns sky-blue.
3. Send: pick a device in the list (Mac / phone) or use *Share → Send to open devices* (TV).
4. On Android 11+ ATV Basic needs "All files access" once:
   `adb shell appops set io.github.idrisokys.atvbasic MANAGE_EXTERNAL_STORAGE allow`

## Under the hood
- **Discovery:** mDNS service `_qshare._tcp` (attributes `n` = name, `i` = id).
- **Transport:** plain HTTP on the LAN — `POST /u` (file), `POST /c` (clipboard), `GET /m` `GET /f` `DELETE /x` `POST /d` (notes sync), `POST /b` `POST /g` (fast bundle transfer, Plan ⇄ Plan only).
- **Core:** `qshare_core/` (Rust, std-only) — server, client, sync, Unicode folding — reused by all three apps; each platform picks its behaviour through `Config`/`Scope`.
- **UI stays native:** Swift/SwiftUI on macOS, Kotlin on Android.

## Build
| Project | How |
|---|---|
| Plan | `./build.sh` (Xcode CLT + Rust) → `Plan.app`, `Plan-macOS.zip` |
| MyLauncher | `gradle assembleRelease` (Android NDK + `cargo-ndk`; arm64-v8a) |
| ATV Basic | `gradle assembleRelease` (NDK + `cargo-ndk`; arm64-v8a + armeabi-v7a) |
| Core tests | `cd qshare_core && cargo test --release` |

## Notes
- The three repos each contain their own copy of `qshare_core`; the copies have drifted slightly (e.g. ATV Basic runs it in `legacy_only` mode). If wire-compatibility matters, consider a git submodule as already suggested in the project READMEs.
- Requirements above are taken from the code (`Info.plist`, `build.gradle`): Plan targets macOS **14.6**, ATV Basic `minSdk` **26**.
