# WxPrint at a Glance

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint is a cross-platform web print service built entirely in Rust, available on Windows, macOS, and Linux. Web pages submit over WebSocket and backend languages (Java, Python, Go, PHP, Node.js, C#…) over HTTP; the service renders server-side and drives the local printer directly — no browser print dialog, no plugin, no external runtime.

Two template kinds cover every printing scenario: **overlay templates** place text, barcodes, QR codes, tables, images, and charts at physical millimeter coordinates onto pre-printed forms (0.01mm precision, batch continuous output, triplicate copies, custom continuous-paper heights), while **HTML templates** take full HTML+CSS with Twig syntax, inject data server-side, and paginate automatically for reports and documents. Both pipelines emit vector PDF, and preview, print, and export are pixel-for-pixel identical.

One component, three forms: a **resident tray** (the desktop default — autostart, settings dialog, and a native print preview window with paging, zoom, a millimeter ruler, and printer/paper/orientation switching), a **headless server** (`--install` registers it with systemd/launchd/Windows services for unattended deployment), and a **visual designer** (import and calibrate scanned backgrounds, drag elements, bind variables, preview with sample data, test-print).

Security and integration are equally complete: token authentication, HTTPS/WSS (self-signed or custom certificates), URL data sources, a hosted JS SDK (`wxprint.js`), a Lodop-style script API, examples in 8 backend languages, and a 23-category feature gallery; 21 interface languages, dark and light themes, and built-in update checks. From e-commerce waybills to financial statements, from a single desktop to a LAN print server, one package does it all.

## Download

- [Documentation](https://www.oupula.com/wiki/wxprint.html)
- [Download](https://www.oupula.com/download/wxprint.html)
- [Changelog](https://github.com/oupula/wxprint/releases)
- [Products](https://www.oupula.com/products.html)

## Online Install (Recommended) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Runtime dependency: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manual installation

- **wxprint-designer** → `wxprint-designer_*` packages ([Download](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Runtime dependency)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Contents
| Chapter | Topics |
|---|---|
| Chapter 1 Introduction & Quick Start | Components, features, requirements, installation, first print |
| Chapter 2 Architecture & Deployment Forms | Three forms, render pipelines, job lifecycle, output layer |
| Chapter 3 Server, Configuration & Security | Headless service, system-service registration, config.json field reference, auth & TLS |
| Chapter 4 HTTP API Reference | Per-endpoint parameter tables, request/response examples, error codes |
| Chapter 5 WebSocket Protocol & JS SDK | Message/event field tables, SDK method reference, code samples |
| Chapter 6 Script API Reference | Verb-by-verb parameters, complete curl/JS samples |
| Chapter 7 Template Format Reference | Element field tables, variables & filters, printer calibration, a complete template |
| Chapter 8 Print Designer | Canvas & elements, property panel, background calibration, preview & test print |
| Chapter 9 Tray & Print Preview | Tray menu, settings dialog, native preview window |
| Chapter 10 Integration Guide & Code Samples | Complete code for Python/Node/Java/Go/PHP/C#/Ruby, web integration |
| Chapter 11 Troubleshooting | FAQ and known issues |

---

© 2009–2026 Oupula Tech · All Rights Reserved

[Products](https://www.oupula.com/products.html) · [Terms of Service](https://www.oupula.com/terms.html) · [Privacy Policy](https://www.oupula.com/privacy.html)
