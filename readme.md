<p align="center">
  <img src="images/logo.png" alt="EasyReq Logo" width="88" height="88" />
</p>

<h1 align="center">EasyReq</h1>

<p align="center">
  <a href="#english">English</a> · <a href="#turkce">Türkçe</a>
</p>

---

<a id="english"></a>

**EasyReq** is a fast, security-first, local-first desktop API client built on native Rust. Test **REST, SOAP/WSDL, GraphQL, WebSocket, and AI/LLM SSE streams** in one lightweight app — with no forced cloud account, no telemetry, and no plaintext secrets on disk.

## Download

| Platform | Installer | Download |
| :--- | :--- | :--- |
| Windows (x64) | `EasyReq_1.0_setup.exe` | [Download (.exe)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_setup.exe) |
| macOS (Apple Silicon) | `EasyReq_1.0_aarch64.dmg` | [Download (.dmg)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_aarch64.dmg) |
| Linux (Debian / Ubuntu) | `EasyReq_1.0_amd64.deb` | [Download (.deb)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_amd64.deb) |

> All versions: [EasyReq Releases](https://github.com/StarrkF/EasyReq-Releases/releases)

## EasyReq vs. Other API Clients

| Feature | EasyReq | Other Clients |
| :--- | :--- | :--- |
| Engine & Memory | Native Rust — low RAM, fast startup | Heavy Electron runtime |
| Offline & Local-First | Yes — no account required | Account / cloud-pushed |
| Secret Storage | OS Keychain only (`{{VAR}}` refs) | Cloud / plaintext risk |
| Sensitive Data Leak Scanner | Built-in (detect & 1-click mask) | Not included |
| Mini-Benchmark (`p50 / p95 / p99`) | Built-in concurrent load test | Requires external tools |
| Protocols | REST, SOAP/WSDL, GraphQL, WS, SSE | Partial / fragmented |
| AI / LLM SSE Live Text | Built-in token-by-token reader | Raw event logs only |
| Streaming Multipart Upload | Direct from disk (no RAM spike) | Buffered in memory |
| mTLS & Custom CA (PEM) | Built-in | Often limited / paid |

## Highlights
- **REST & OpenAPI 3.x:** cURL paste auto-fill, streaming file uploads, response chaining, declarative tests, and Response Diff.
- **SOAP / XML & WSDL:** SOAP 1.1/1.2 envelopes, WSDL generator, syntax highlighting, and searchable Structured XML view.
- **GraphQL:** Split Query & Variables editors, schema introspection explorer, and HTTP 200 error detection.
- **WebSocket (`ws://` / `wss://`):** Real-time log, text/hex/base64/file frames, and opt-in auto-reconnect on unexpected drops.
- **SSE Live Text (AI Ready):** Token-by-token stream reader for LM Studio, OpenAI & Anthropic with raw event toggle.
- **Security-First:** Zero plaintext secrets (OS Keychain only), strict TLS defaults, mTLS/custom CA, log masking, and built-in leak detection.

---

<a id="turkce"></a>
<details>
<summary><strong>Türkçe Açıklama ve İndirme Bağlantıları (Açmak için tıklayın)</strong></summary>

<br />

**EasyReq**, native Rust tabanlı, güvenlik ve performans odaklı yerel (local-first) bir masaüstü API istemcisidir. **REST, SOAP/WSDL, GraphQL, WebSocket ve AI/LLM SSE akışlarını** tek bir hafif uygulamada test edin — zorunlu bulut hesabı yok, telemetri yok, diskte düz metin şifre/anahtar yok.

## İndir

| Platform | Kurulum Dosyası | İndirme Linki |
| :--- | :--- | :--- |
| Windows (x64) | `EasyReq_1.0_setup.exe` | [İndir (.exe)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_setup.exe) |
| macOS (Apple Silicon) | `EasyReq_1.0_aarch64.dmg` | [İndir (.dmg)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_aarch64.dmg) |
| Linux (Debian / Ubuntu) | `EasyReq_1.0_amd64.deb` | [İndir (.deb)](https://github.com/StarrkF/EasyReq-Releases/releases/latest/download/EasyReq_1.0_amd64.deb) |

> Tüm sürümler: [EasyReq Releases](https://github.com/StarrkF/EasyReq-Releases/releases)

## EasyReq ve Diğer Uygulamalar

| Özellik | EasyReq | Diğer Uygulamalar |
| :--- | :--- | :--- |
| Altyapı & Bellek | Native Rust — düşük RAM, hızlı açılış | Ağır Electron tabanlı |
| Yerel & Çevrimdışı Çalışma | Evet — hesap gerekmez | Hesap / bulut odaklı |
| Gizli Veri (Secret) Saklama | Yalnızca OS Keychain (`{{VAR}}`) | Bulut / düz metin riski |
| Hassas Veri Sızıntı Tarayıcı | Dahili (uyarı + tek tık maskeleme) | Yok |
| Mini-Benchmark (`p50 / p95 / p99`) | Dahili paralel yük testi | Harici araç gerekir |
| Protokoller | REST, SOAP/WSDL, GraphQL, WS, SSE | Kısmi / dağınık |
| AI / LLM SSE Canlı Metin | Dahili kelime kelime okuma | Sadece ham event log |
| Streaming Multipart Yükleme | Diskten doğrudan (RAM şişmez) | Bellekte tutulur |
| mTLS & Özel CA (PEM) | Dahili | Genellikle sınırlı / ücretli |

## Öne Çıkanlar
- **REST & OpenAPI 3.x:** Doğrudan cURL yapıştırma, streaming dosya yükleme, yanıt zincirleme, deklaratif testler ve Response Diff.
- **SOAP / XML & WSDL:** SOAP 1.1/1.2 zarfları, WSDL üretici, renklendirilmiş XML ve aranabilir Structured XML tablosu.
- **GraphQL:** Ayrı Query & Variables editörleri, şema keşfi ve HTTP 200 dönen hataları yakalama.
- **WebSocket (`ws://` / `wss://`):** Canlı akış, metin/hex/base64/dosya gönderimi ve istem dışı kopmalarda isteğe bağlı otomatik bağlanma.
- **SSE Canlı Metin (AI Hazır):** LM Studio, OpenAI ve Anthropic akışlarını okunabilir metin veya ham event olarak canlı izleme.
- **Öncelik Güvenlik:** Sıfır düz metin secret (OS Keychain), varsayılan TLS doğrulaması, mTLS/özel CA, log maskeleme ve sızıntı tarayıcı.

</details>
