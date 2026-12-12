# Plan · MyLauncher · ATV Basic — ekosistem

[English](ECOSYSTEM.md) · **Türkçe**

Üç küçük uygulama, tek fikir: **kendi cihazların birbiriyle doğrudan konuşsun — bulut yok, hesap yok, eşleştirme ekranı yok.**
Üçü de aynı yerel ağ protokolünü (*QuickShare*; Rust'ta tek bir `qshare_core` crate'i olarak yazıldı) konuşur. Aynı Wi-Fi'de paylaşımı açık olan her cihaz kendiliğinden listede görünür.

![Mimari](architecture-tr.png)

| Uygulama | Çalıştığı yer | Ne işe yarar |
|---|---|---|
| **Plan** | macOS 14.6+, Apple Silicon | Menü çubuğunda arama, hızlı not/link ekleme, tam pencere "Notlarım" ve Hızlı Paylaş |
| **MyLauncher** (MyL) | Android 10+ (API 29), arm64-v8a | Notlar/linkler klasörü ("Notlarım"), galeri, dosyalar ve Hızlı Paylaş olan telefon launcher'ı |
| **ATV Basic** | Android TV 8.0+ (API 26), arm64-v8a / armeabi-v7a | Sade TV launcher'ı: duvar kağıdı, saat, 6 favori uygulama, dosya yöneticisi ve Hızlı Paylaş |

## Kim kiminle ne yapabilir

| Çift | Dosya gönder | Notlarım / Link eşitleme | Pano |
|---|:---:|:---:|:---:|
| **Plan ⇄ MyLauncher** | ✅ çift yönlü | ✅ otomatik, çift yönlü | ✅ Mac → telefon |
| **Plan ⇄ ATV Basic** | ✅ çift yönlü | — | — |
| **MyLauncher ⇄ ATV Basic** | ✅ çift yönlü | — (TV'de kapalı) | — |

### Plan ⇄ MyLauncher — "tam" çift
- **Otomatik eşitleme:** Hızlı Paylaş açıkken Plan, `~/Link` klasörünü telefondaki `Link` klasörüyle aynı tutar. Cihaz göründükten ~2 sn sonra eşitler, kaybolup yeniden görünürse tekrar eşitler, fark yoksa sessiz kalır. Android'de tarama servis başlayınca ve ağ değişince çalışır.
- **Üç eşitleme modu** (Mac'te ⇄ düğmesi): *Bu cihaza göre*, *Karşıdaki cihaza göre*, *İki cihazda aynı olsun*. Yalnızca ilk ikisi siler.
- **Dosya gönderme:** Plan'dan **⌃⌥S** ya da Finder → Paylaş → *Notlarım*; MyLauncher'dan Paylaş penceresi. Klasörler yolda zip'lenir.
- **Pano:** paylaşım açıkken Mac'te kopyalanan metin/link telefonun panosuna da kopyalanır.

### Plan ⇄ ATV Basic ve MyLauncher ⇄ ATV Basic — "dosya gönder" çiftleri
- TV dosyaları doğrudan **İndirilenler**'e alır; aynı adlı dosya üzerine yazılmaz (`ad_1.uzantı`).
- TV'den dosya göndermek için yerleşik dosya yöneticisinde (dock'taki 6. simge) bir ya da birkaç dosya seç → **Gönder**; dosyalar o an paylaşımı açık olan *tüm* cihazlara gider (TV'de bilinçli olarak cihaz seçme ekranı yok).
- ATV Basic'te not eşitleme bilinçli olarak **kapalı**: sunucu bu uç noktalara hata döner.

## Hızlı başlangıç
1. Tüm cihazları **aynı Wi-Fi / yerel ağa** al.
2. Her cihazda paylaşımı **aç**:
   - Plan: menü çubuğu panelindeki anten düğmesi (ya da **⌃⌥P**) — açıkken simge kırmızı olur.
   - MyLauncher: Hızlı Paylaş anahtarı (servis başlar, cihaz duyurulur).
   - ATV Basic: Ayarlar simgesinin yanındaki paylaşım simgesi gök mavisi olur.
3. Gönder: listeden cihazı seç (Mac / telefon) ya da *Paylaş → Açık cihazlara gönder* (TV).
4. Android 11+ üzerinde ATV Basic bir kez "Tüm dosyalara erişim" izni ister:
   `adb shell appops set io.github.idrisokys.atvbasic MANAGE_EXTERNAL_STORAGE allow`

## Kaputun altında
- **Keşif:** mDNS servisi `_qshare._tcp` (öznitelikler: `n` = ad, `i` = kimlik).
- **Aktarım:** yerel ağda düz HTTP — `POST /u` (dosya), `POST /c` (pano), `GET /m` `GET /f` `DELETE /x` `POST /d` (not eşitleme), `POST /b` `POST /g` (hızlı paket aktarımı, yalnızca Plan ⇄ Plan).
- **Çekirdek:** `qshare_core/` (Rust, yalnızca std) — sunucu, istemci, eşitleme, Unicode sadeleştirme — üç uygulamada ortak; her platform davranışını `Config`/`Scope` ile seçer.
- **Arayüz yerel kalır:** macOS'ta Swift/SwiftUI, Android'de Kotlin.

## Derleme
| Proje | Nasıl |
|---|---|
| Plan | `./build.sh` (Xcode CLT + Rust) → `Plan.app`, `Plan-macOS.zip` |
| MyLauncher | `gradle assembleRelease` (Android NDK + `cargo-ndk`; arm64-v8a) |
| ATV Basic | `gradle assembleRelease` (NDK + `cargo-ndk`; arm64-v8a + armeabi-v7a) |
| Çekirdek testleri | `cd qshare_core && cargo test --release` |

## Notlar
- Üç depoda da `qshare_core`'un ayrı bir kopyası var ve kopyalar biraz birbirinden ayrışmış (ör. ATV Basic `legacy_only` kipinde çalışıyor). Protokol uyumu önemliyse proje README'lerinde önerildiği gibi git submodule kullanmak mantıklı.
- Yukarıdaki gereksinimler koddan alındı (`Info.plist`, `build.gradle`): Plan **macOS 14.6**, ATV Basic `minSdk` **26** hedefliyor.
