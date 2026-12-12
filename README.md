<div align="center">
  
[![LockAway Client](https://raw.githubusercontent.com/memida1/Lock_Client/main/logo/eng.png)](https://github.com/memida1/Lock_Client)
[![English](https://img.shields.io/badge/lang-English-1f6feb?style=for-the-badge)](README.md)
[![Русский](https://img.shields.io/badge/язык-Русский-555?style=for-the-badge)](README.ru.md)

![Android](https://img.shields.io/badge/Android-ready-3DDC84?logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-ready-0078D6?logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-in%20progress-FCC624?logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-planned-999999?logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-planned-999999?logo=apple&logoColor=white)

![sing-box](https://img.shields.io/badge/sing--box-1.14.8-6E40C9)
![Xray-core](https://img.shields.io/badge/Xray--core-26.11.9-2EA043)
![Kotlin](https://img.shields.io/badge/Kotlin-2.4.10-7F52FF?logo=kotlin&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.11.1-4285F4?logo=jetpackcompose&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)

</div>

---

LockAway Client connects to your VPN servers and subscriptions with a single tap, picks the right engine
(sing-box or Xray-core) for each protocol, and keeps your traffic protected even when the connection drops.
One codebase and one interface for Android and Windows.

## ✨ Features

### Connection
- **Two engines** — sing-box and Xray-core; the client builds the config for whichever engine handles the protocol.
- **Subscriptions** — import by link, automatic background updates, provider icons, traffic and expiry info.
- **Import from anywhere** — paste a link, read the clipboard, open a file, scan a QR code (Android), or use
  `lockaway://` / `happ://` deep links.
- **Ping and sorting** — check server latency and sort the list.
- **MUX and sniffing** — optional multiplexing (Xray) and traffic sniffing for accurate routing.

### Protection
- **Kill Switch** — blocks all traffic if the VPN connection drops.
- **UDP Block** — optional blocking of UDP traffic.
- **Always-on** — reconnects automatically (Android).
- **Connectivity check** — re-checks the tunnel when the screen turns on and reconnects if needed.

### Routing
- **Smart routing** — rules from the subscription's JSON response are applied automatically.
- **Routing profiles** — import ready-made routing profiles.
- **Per-app routing** — choose which apps go through the VPN (Android).
- **GeoIP / GeoSite** — bundled geo databases.

### Customization
- **Themes** — built-in light and dark themes plus your own: a full editor with an eyedropper, palette,
  3-color gradient and around 40 separately colorable interface elements.
- **Background image** — JPG, PNG or WebP, automatically compressed to WebP, with dimming, blur and parallax.
- **Share themes** — send a theme as a file to any messenger; import someone else's in one tap.
- **Two languages** — English and Russian.

### Convenience
- **Start with the system** and **connect on launch**.
- **System tray** with quick server switching (Windows).
- **Usage statistics** — traffic, session time, favorite servers.
- **Memory monitor** — the app's RAM usage on screen.
- **Branded installer** — Windows MSI that updates an existing installation in place.

## 🌐 Supported protocols

| Protocol | Notes |
|---|---|
| **VLESS** | TLS, REALITY, XTLS Vision |
| **VMess** | |
| **Trojan** | |
| **Shadowsocks** | |
| **ShadowsocksR** | |
| **Hysteria** | |
| **Hysteria 2** | |
| **TUIC** | |
| **WireGuard** | |
| **SOCKS / HTTP** | |

**Transports:** TCP, WebSocket, gRPC, HTTP/2, HTTPUpgrade, XHTTP (SplitHTTP), QUIC, mKCP.
**Security:** TLS, REALITY.

## 📱 Platforms

| Platform | Status | Package |
|---|---|---|
| Android 10+ | ✅ Ready | APK (arm64-v8a, armeabi-v7a, x86_64) |
| Windows 10/11 x64 | ✅ Ready | MSI (English / Russian) |
| Linux | 🚧 In progress | DEB / RPM |
| macOS | 🗓 Planned | — |
| iOS | 🗓 Planned | — |

## 🛠 Technology

| Component | Version |
|---|---|
| sing-box | 1.14.8 |
| Xray-core | 26.11.9 |
| hev-socks5-tunnel (Android TUN) | from SocksTun 8.0 |
| Kotlin | 2.4.10 |
| Compose Multiplatform | 1.11.1 |
| Material 3 | 1.9.0 |
| Java | 21 |
| Android SDK | min 29 · target 35 · compile 36 |
| Android Gradle Plugin | 8.13.0 |
| Kotlin Coroutines | 1.10.2 |
| Jackson | 2.19.0 |
| JNA (Windows integration) | 5.15.0 |
| SLF4J / Logback | 2.0.17 / 1.5.18 |
| ZXing (QR scanning) | 4.3.0 |

The core versions are pinned and every downloaded archive is verified by its SHA-256 checksum during the build.

**Architecture:** clean architecture with separate modules — `core`, `domain`, `application`,
`infrastructure`, `infrastructure-desktop`, a shared Compose UI and the Android app.

## 🗺 Roadmap

- [x] Android client
- [x] Windows client
- [x] sing-box and Xray-core integration
- [x] VLESS / REALITY / Hysteria 2 and other protocols
- [x] Subscriptions with JSON routing
- [x] Kill Switch and UDP Block
- [x] Theme editor, background images and theme sharing
- [x] Branded Windows installer
- [ ] Linux client
- [ ] macOS client
- [ ] iOS client

## 💬 Contact

Questions and news: [Telegram](https://t.me/LockClient)

---

<div align="center">

**LockAway Client** — one client, every platform, full control over your connection.

</div>

## ⚖️ Legal notice

LockAway Client is client software only. It does **not** provide VPN services, servers or subscriptions,
and it does not ship with any built-in servers. All servers and subscriptions are added by the user,
who is solely responsible for where they come from and for using them in accordance with the laws of
their country and the terms of their provider.

The software is provided "as is", without warranty of any kind.
