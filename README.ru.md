<div align="center">

[![LockAway Client](https://raw.githubusercontent.com/memida1/Lock_Client/main/logo/rus.png)](https://github.com/memida1/Lock_Client)

[![English](https://img.shields.io/badge/lang-English-555?style=for-the-badge)](README.md)
[![Русский](https://img.shields.io/badge/язык-Русский-1f6feb?style=for-the-badge)](README.ru.md)

![Android](https://img.shields.io/badge/Android-готово-3DDC84?logo=android&logoColor=white)
![Windows](https://img.shields.io/badge/Windows-готово-0078D6?logo=windows&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-в%20разработке-FCC624?logo=linux&logoColor=black)
![macOS](https://img.shields.io/badge/macOS-в%20планах-999999?logo=apple&logoColor=white)
![iOS](https://img.shields.io/badge/iOS-в%20планах-999999?logo=apple&logoColor=white)

![sing-box](https://img.shields.io/badge/sing--box-1.14.8-6E40C9)
![Xray-core](https://img.shields.io/badge/Xray--core-26.11.9-2EA043)
![Kotlin](https://img.shields.io/badge/Kotlin-2.4.10-7F52FF?logo=kotlin&logoColor=white)
![Compose Multiplatform](https://img.shields.io/badge/Compose%20Multiplatform-1.11.1-4285F4?logo=jetpackcompose&logoColor=white)
![Java](https://img.shields.io/badge/Java-21-ED8B00?logo=openjdk&logoColor=white)

</div>

---

LockAway Client подключается к вашим VPN-серверам и подпискам в одно касание, сам выбирает подходящее ядро
(sing-box или Xray-core) под каждый протокол и защищает трафик, даже если соединение оборвалось.
Один код и один интерфейс для Android и Windows.

## ✨ Возможности

### Подключение
- **Два ядра** — sing-box и Xray-core; конфигурация собирается под то ядро, которое обслуживает протокол.
- **Подписки** — импорт по ссылке, автообновление в фоне, иконки провайдеров, трафик и срок действия.
- **Импорт откуда угодно** — ссылка, буфер обмена, файл, QR-код (Android), ссылки `lockaway://` и `happ://`.
- **Пинг и сортировка** — проверка задержки серверов и сортировка списка.
- **MUX и sniffing** — мультиплексирование (Xray) и определение трафика для точной маршрутизации.

### Защита
- **Kill Switch** — блокирует весь трафик, если VPN-соединение оборвалось.
- **Блокировка UDP** — по желанию.
- **Always-on** — автоматическое переподключение (Android).
- **Проверка соединения** — при включении экрана туннель проверяется и при необходимости переподключается.

### Маршрутизация
- **Умная маршрутизация** — правила из JSON-ответа сервера подписки применяются автоматически.
- **Профили маршрутизации** — импорт готовых профилей.
- **Маршрутизация по приложениям** — выбор приложений, которые идут через VPN (Android).
- **GeoIP / GeoSite** — встроенные гео-базы.

### Оформление
- **Темы** — встроенные светлая и тёмная плюс свои: полноценный редактор с пипеткой, палитрой,
  градиентом из трёх цветов и примерно 40 отдельно настраиваемыми элементами интерфейса.
- **Картинка на фоне** — JPG, PNG или WebP, автоматически сжимается в WebP; затемнение, размытие и параллакс.
- **Поделиться темой** — отправить тему файлом в любой мессенджер, чужую импортировать в одно касание.
- **Два языка** — русский и английский.

### Удобство
- **Запуск вместе с системой** и **подключение при открытии**.
- **Значок в трее** с быстрым выбором сервера (Windows).
- **Статистика** — трафик, время в сети, любимые серверы.
- **Контроль памяти** — потребление ОЗУ приложением прямо на экране.
- **Свой установщик** — MSI для Windows, который обновляет установленную версию поверх.

## 🌐 Поддерживаемые протоколы

| Протокол | Примечание |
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

**Транспорты:** TCP, WebSocket, gRPC, HTTP/2, HTTPUpgrade, XHTTP (SplitHTTP), QUIC, mKCP.
**Шифрование:** TLS, REALITY.

## 📱 Платформы

| Платформа | Статус | Пакет |
|---|---|---|
| Android 10+ | ✅ Готово | APK (arm64-v8a, armeabi-v7a, x86_64) |
| Windows 10/11 x64 | ✅ Готово | MSI (русский / английский) |
| Linux | 🚧 В разработке | DEB / RPM |
| macOS | 🗓 В планах | — |
| iOS | 🗓 В планах | — |

## 🛠 Технологии

| Компонент | Версия |
|---|---|
| sing-box | 1.14.8 |
| Xray-core | 26.11.9 |
| hev-socks5-tunnel (TUN на Android) | из SocksTun 8.0 |
| Kotlin | 2.4.10 |
| Compose Multiplatform | 1.11.1 |
| Material 3 | 1.9.0 |
| Java | 21 |
| Android SDK | min 29 · target 35 · compile 36 |
| Android Gradle Plugin | 8.13.0 |
| Kotlin Coroutines | 1.10.2 |
| Jackson | 2.19.0 |
| JNA (интеграция с Windows) | 5.15.0 |
| SLF4J / Logback | 2.0.17 / 1.5.18 |
| ZXing (сканирование QR) | 4.3.0 |

Версии ядер зафиксированы, и каждый скачанный при сборке архив проверяется по контрольной сумме SHA-256.

**Архитектура:** чистая архитектура с отдельными модулями — `core`, `domain`, `application`,
`infrastructure`, `infrastructure-desktop`, общий интерфейс на Compose и Android-приложение.

## 🗺 Планы

- [x] Клиент для Android
- [x] Клиент для Windows
- [x] Интеграция sing-box и Xray-core
- [x] VLESS / REALITY / Hysteria 2 и другие протоколы
- [x] Подписки с маршрутизацией из JSON
- [x] Kill Switch и блокировка UDP
- [x] Редактор тем, картинки на фоне и обмен темами
- [x] Свой установщик для Windows
- [ ] Клиент для Linux
- [ ] Клиент для macOS
- [ ] Клиент для iOS

## 💬 Связь

Вопросы и новости: [Telegram](https://t.me/LockClient)

---

<div align="center">

**LockAway Client** — один клиент, все платформы, полный контроль над подключением.

</div>

## ⚖️ Правовая информация

LockAway Client — это только клиентское программное обеспечение. Он **не** предоставляет VPN-услуги,
серверы или подписки и не содержит встроенных серверов. Все серверы и подписки пользователь добавляет
сам и самостоятельно отвечает за их происхождение и за использование в соответствии с законодательством
своей страны и условиями своего провайдера.

Программа предоставляется «как есть», без каких-либо гарантий.
