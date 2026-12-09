# WxPrint Bir Bakışta

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint, tamamen Rust ile yazılmış, Windows, macOS ve Linux üzerinde kullanılabilen çapraz platformlu bir web yazdırma servisidir. Web sayfaları WebSocket üzerinden, arka uç dilleri (Java, Python, Go, PHP, Node.js, C#…) HTTP üzerinden gönderir; servis belgeyi sunucu tarafında işler ve yerel yazıcıyı doğrudan sürer — tarayıcı yazdırma iletişim kutusu yok, eklenti yok, harici çalışma zamanı yok.

İki şablon türü her yazdırma senaryosunu kapsar: **kaplama şablonları** metni, barkodları, QR kodları, tabloları, görselleri ve grafikleri önceden basılı formlar üzerinde fiziksel milimetre koordinatlarına yerleştirir (0,01 mm hassasiyet, toplu sürekli çıktı, üç nüsha kopyalar, özel sürekli kâğıt yükseklikleri); **HTML şablonları** ise Twig sözdizimli tam HTML+CSS alır, veriyi sunucu tarafında yerleştirir ve raporlar ile belgeler için otomatik olarak sayfalara böler. İki hat da vektörel PDF üretir; önizleme, yazdırma ve dışa aktarım piksel piksel aynıdır.

Tek bileşen, üç biçim: **yerleşik tepsi** (masaüstü varsayılanı — otomatik başlatma, ayarlar penceresi ve sayfalama, yakınlaştırma, milimetre cetveli ile yazıcı/kâğıt/yön değiştirme sunan yerel bir yazdırma önizleme penceresi), **arayüzsüz sunucu** (`--install` onu gözetimsiz dağıtım için systemd/launchd/Windows servislerine kaydeder) ve **görsel tasarımcı** (taranmış arka planları içe aktarma ve kalibre etme, eleman sürükleme, değişken bağlama, örnek veriyle önizleme, deneme baskısı).

Güvenlik ve entegrasyon da aynı derecede eksiksizdir: token kimlik doğrulaması, HTTPS/WSS (kendinden imzalı ya da özel sertifikalar), URL veri kaynakları, sunucuda barındırılan JS SDK (`wxprint.js`), Lodop tarzı betik API'si, 8 arka uç dilinde örnekler ve 23 kategorili bir özellik galerisi; 21 arayüz dili, koyu ve açık temalar, gömülü güncelleme denetimi. E-ticaret yol belgelerinden finansal ekstrelere, tek bir masaüstünden yerel ağ yazdırma sunucusuna kadar tek bir paket hepsini yapar.

## İndir

- [Belgeler](https://www.oupula.com/wiki/wxprint.html)
- [İndir](https://www.oupula.com/download/wxprint.html)
- [Değişiklik günlüğü](https://github.com/oupula/wxprint/releases)
- [Ürünler](https://www.oupula.com/products.html)

## Çevrimiçi Kurulum (Önerilen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Çalışma zamanı bağımlılığı: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuel kurulum

- **wxprint-designer** → `wxprint-designer_*` packages ([İndir](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Çalışma zamanı bağımlılığı)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## İçindekiler
| Bölüm | Konular |
|---|---|
| 1. Bölüm Giriş ve Hızlı Başlangıç | Bileşenler, özellikler, gereksinimler, kurulum, ilk yazdırma |
| 2. Bölüm Mimari ve Dağıtım Biçimleri | Üç biçim, işleme hatları, iş yaşam döngüsü, çıktı katmanı |
| 3. Bölüm Sunucu, Yapılandırma ve Güvenlik | Arayüzsüz servis, sistem servisi kaydı, config.json alan başvurusu, kimlik doğrulama ve TLS |
| 4. Bölüm HTTP API Başvurusu | Uç nokta uç nokta parametre tabloları, istek/yanıt örnekleri, hata kodları |
| 5. Bölüm WebSocket Protokolü ve JS SDK | Mesaj/olay alan tabloları, SDK yöntem başvurusu, kod örnekleri |
| 6. Bölüm Betik API Başvurusu | Fiil fiil parametreler, eksiksiz curl/JS örnekleri |
| 7. Bölüm Şablon Biçimi Başvurusu | Eleman alan tabloları, değişkenler ve filtreler, yazıcı kalibrasyonu, eksiksiz bir şablon |
| 8. Bölüm Yazdırma Tasarımcısı | Tuval ve elemanlar, özellik paneli, arka plan kalibrasyonu, önizleme ve deneme baskısı |
| 9. Bölüm Tepsi ve Yazdırma Önizlemesi | Tepsi menüsü, ayarlar penceresi, yerel önizleme penceresi |
| 10. Bölüm Entegrasyon Kılavuzu ve Kod Örnekleri | Python/Node/Java/Go/PHP/C#/Ruby için eksiksiz kod, web entegrasyonu |
| 11. Bölüm Sorun Giderme | SSS ve bilinen sorunlar |

---

© 2009–2026 Oupula Tech · Tüm hakları saklıdır

[Ürünler](https://www.oupula.com/products.html) · [Hizmet Şartları](https://www.oupula.com/terms.html) · [Gizlilik Politikası](https://www.oupula.com/privacy.html)
