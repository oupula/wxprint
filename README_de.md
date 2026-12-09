# WxPrint auf einen Blick

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint ist ein plattformübergreifender Web-Druckdienst, vollständig in Rust gebaut und verfügbar für Windows, macOS und Linux. Webseiten übermitteln über WebSocket, Backend-Sprachen (Java, Python, Go, PHP, Node.js, C#…) über HTTP; der Dienst rendert serverseitig und steuert den lokalen Drucker direkt an — ohne Browser-Druckdialog, ohne Plugin, ohne externe Laufzeit.

Zwei Template-Arten decken jedes Druckszenario ab: **Overlay-Templates** platzieren Text, Barcodes, QR-Codes, Tabellen, Bilder und Diagramme an physischen Millimeterkoordinaten auf vorbedruckten Formularen (0,01 mm Präzision, Batch-Endlosausgabe, Durchschläge in dreifacher Ausfertigung, individuelle Endlospapier-Höhen), während **HTML-Templates** volles HTML+CSS mit Twig-Syntax entgegennehmen, die Daten serverseitig injizieren und für Berichte und Dokumente automatisch paginieren. Beide Pipelines erzeugen Vektor-PDF, und Vorschau, Druck und Export sind pixelgenau identisch.

Eine Komponente, drei Formen: ein **residentes Tray-Programm** (der Desktop-Standard — Autostart, Einstellungsdialog und ein natives Druckvorschaufenster mit Blättern, Zoom, Millimeter-Lineal und Wechsel von Drucker/Papier/Ausrichtung), ein **Headless-Server** (`--install` registriert ihn bei systemd/launchd/Windows-Diensten für den unbeaufsichtigten Einsatz) und ein **visueller Designer** (gescannte Hintergründe importieren und kalibrieren, Elemente ziehen, Variablen binden, Vorschau mit Beispieldaten, Testdruck).

Sicherheit und Integration sind gleichermaßen vollständig: Token-Authentifizierung, HTTPS/WSS (selbstsignierte oder eigene Zertifikate), URL-Datenquellen, ein gehostetes JS-SDK (`wxprint.js`), eine Lodop-artige Skript-API, Beispiele in 8 Backend-Sprachen und eine Feature-Galerie mit 23 Kategorien; 21 Oberflächensprachen, dunkles und helles Design sowie eingebaute Update-Prüfungen. Vom E-Commerce-Frachtbrief bis zur Finanzabrechnung, vom einzelnen Desktop bis zum LAN-Druckserver — ein Paket deckt alles ab.

## Herunterladen

- [Dokumentation](https://www.oupula.com/wiki/wxprint.html)
- [Herunterladen](https://www.oupula.com/download/wxprint.html)
- [Änderungsprotokoll](https://github.com/oupula/wxprint/releases)
- [Produkte](https://www.oupula.com/products.html)

## Online-Installation (empfohlen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Laufzeit-Abhängigkeit: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Anleitung zur manuellen Installation

- **wxprint-designer** → `wxprint-designer_*` packages ([Herunterladen](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Laufzeit-Abhängigkeit)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Inhalt
| Kapitel | Themen |
|---|---|
| Kapitel 1 Einführung & Schnellstart | Komponenten, Funktionen, Voraussetzungen, Installation, erster Druck |
| Kapitel 2 Architektur & Bereitstellungsformen | Drei Formen, Render-Pipelines, Lebenszyklus eines Auftrags, Ausgabeschicht |
| Kapitel 3 Server, Konfiguration & Sicherheit | Headless-Dienst, Systemdienst-Registrierung, config.json-Feldreferenz, Auth & TLS |
| Kapitel 4 HTTP-API-Referenz | Parameter-Tabellen je Endpunkt, Request/Response-Beispiele, Fehlercodes |
| Kapitel 5 WebSocket-Protokoll & JS-SDK | Feld-Tabellen zu Nachrichten/Ereignissen, SDK-Methodenreferenz, Codebeispiele |
| Kapitel 6 Skript-API-Referenz | Parameter Verb für Verb, vollständige curl/JS-Beispiele |
| Kapitel 7 Template-Format-Referenz | Element-Feldtabellen, Variablen & Filter, Drucker-Kalibrierung, ein vollständiges Template |
| Kapitel 8 Druck-Designer | Canvas & Elemente, Eigenschaften-Panel, Hintergrund-Kalibrierung, Vorschau & Testdruck |
| Kapitel 9 Tray & Druckvorschau | Tray-Menü, Einstellungsdialog, natives Vorschaufenster |
| Kapitel 10 Integrationsleitfaden & Codebeispiele | Vollständiger Code für Python/Node/Java/Go/PHP/C#/Ruby, Web-Integration |
| Kapitel 11 Fehlerbehebung | FAQ und bekannte Probleme |

---

© 2009–2026 Oupula Tech · Alle Rechte vorbehalten

[Produkte](https://www.oupula.com/products.html) · [Nutzungsbedingungen](https://www.oupula.com/terms.html) · [Datenschutz](https://www.oupula.com/privacy.html)
