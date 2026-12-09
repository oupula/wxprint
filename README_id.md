# WxPrint dalam Sekilas Pandang

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint adalah layanan cetak web lintas platform yang dibangun sepenuhnya dengan Rust, tersedia di Windows, macOS, dan Linux. Halaman web mengirimkan lewat WebSocket dan bahasa backend (Java, Python, Go, PHP, Node.js, C#…) lewat HTTP; layanan merender di sisi server dan mengendalikan pencetak lokal secara langsung — tanpa dialog cetak peramban, tanpa plugin, tanpa runtime eksternal.

Dua jenis templat mencakup setiap skenario pencetakan: **templat overlay** menempatkan teks, barcode, kode QR, tabel, gambar, dan grafik pada koordinat milimeter fisik di atas formulir pra-cetak (presisi 0,01mm, keluaran batch menerus, salinan rangkap tiga, tinggi kertas menerus kustom), sementara **templat HTML** menerima HTML+CSS penuh dengan sintaks Twig, menyuntikkan data di sisi server, dan membagi halaman secara otomatis untuk laporan dan dokumen. Kedua pipeline menghasilkan PDF vektor, dan pratinjau, pencetakan, serta ekspor identik piksel demi piksel.

Satu komponen, tiga wujud: **tray resident** (pilihan bawaan desktop — mulai otomatis, dialog pengaturan, dan jendela pratinjau cetak natif dengan navigasi halaman, zoom, penggaris milimeter, serta pengalihan pencetak/kertas/orientasi), **server headless** (`--install` mendaftarkannya ke systemd/launchd/layanan Windows untuk penyebaran tanpa pengawasan), dan **desainer visual** (impor dan kalibrasi latar hasil pemindaian, seret elemen, ikatkan variabel, pratinjau dengan data contoh, cetak uji).

Keamanan dan integrasi sama lengkapnya: autentikasi token, HTTPS/WSS (sertifikat self-signed atau kustom), sumber data URL, JS SDK yang dihosting (`wxprint.js`), API skrip gaya Lodop, contoh dalam 8 bahasa backend, dan galeri fitur 23 kategori; 21 bahasa antarmuka, tema gelap dan terang, serta pemeriksaan pembaruan bawaan. Dari surat jalan e-commerce hingga laporan keuangan, dari satu desktop hingga server cetak LAN, satu paket menangani semuanya.

## Unduh

- [Dokumentasi](https://www.oupula.com/wiki/wxprint.html)
- [Unduh](https://www.oupula.com/download/wxprint.html)
- [Catatan Perubahan](https://github.com/oupula/wxprint/releases)
- [Produk](https://www.oupula.com/products.html)

## Instalasi Online (Disarankan) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Komponen dependensi: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalasi manual

- **wxprint-designer** → `wxprint-designer_*` packages ([Unduh](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Komponen dependensi)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Daftar Isi
| Bab | Topik |
|---|---|
| Bab 1 Pengantar & Panduan Cepat | Komponen, fitur, persyaratan, instalasi, cetakan pertama |
| Bab 2 Arsitektur & Bentuk Penyebaran | Tiga wujud, pipeline rendering, siklus hidup tugas, lapisan keluaran |
| Bab 3 Server, Konfigurasi & Keamanan | Layanan headless, pendaftaran layanan sistem, referensi bidang config.json, autentikasi & TLS |
| Bab 4 Referensi API HTTP | Tabel parameter per endpoint, contoh permintaan/tanggapan, kode galat |
| Bab 5 Protokol WebSocket & JS SDK | Tabel bidang pesan/event, referensi metode SDK, contoh kode |
| Bab 6 Referensi API Skrip | Parameter verb demi verb, contoh curl/JS lengkap |
| Bab 7 Referensi Format Templat | Tabel bidang elemen, variabel & filter, kalibrasi pencetak, satu templat lengkap |
| Bab 8 Desainer Cetak | Kanvas & elemen, panel properti, kalibrasi latar belakang, pratinjau & cetak uji |
| Bab 9 Tray & Pratinjau Cetak | Menu tray, dialog pengaturan, jendela pratinjau natif |
| Bab 10 Panduan Integrasi & Contoh Kode | Kode lengkap untuk Python/Node/Java/Go/PHP/C#/Ruby, integrasi web |
| Bab 11 Penanganan Masalah | FAQ dan masalah yang diketahui |

---

© 2009–2026 Oupula Tech · Hak Cipta Dilindungi

[Produk](https://www.oupula.com/products.html) · [Ketentuan Layanan](https://www.oupula.com/terms.html) · [Kebijakan Privasi](https://www.oupula.com/privacy.html)
