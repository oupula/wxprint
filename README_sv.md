# WxPrint i korthet

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint är en plattformsoberoende webbutskriftstjänst helt byggd i Rust, tillgänglig för Windows, macOS och Linux. Webbsidor skickar in via WebSocket och backend-språk (Java, Python, Go, PHP, Node.js, C#…) via HTTP; tjänsten renderar på serversidan och styr den lokala skrivaren direkt — utan webbläsarens utskriftsdialog, utan plugin, utan extern runtime.

Två malltyper täcker alla utskriftsscenarier: **overlay-mallar** placerar text, streckkoder, QR-koder, tabeller, bilder och diagram vid fysiska millimeterkoordinater på förtryckta formulär (0,01 mm precision, kontinuerlig batchutmatning, kopior i triupplaga, anpassade höjder för kontinuerligt papper), medan **HTML-mallar** tar fullständig HTML+CSS med Twig-syntax, injicerar data på serversidan och paginerar automatiskt för rapporter och dokument. Båda pipelines ger vektor-PDF, och förhandsvisning, utskrift och export är pixelidentiska.

En komponent, tre former: ett **resident tray-program** (skrivbordsstandarden — autostart, inställningsdialog och ett native förhandsvisningsfönster med sidbläddring, zoom, millimeterlinjal och byte av skrivare/papper/orientering), en **headless server** (`--install` registrerar den hos systemd/launchd/Windows-tjänster för obemannad driftsättning) och en **visuell designer** (importera och kalibrera skannade bakgrunder, dra element, bind variabler, förhandsgranska med exempeldata, testutskrift).

Säkerheten och integrationen är lika kompletta: token-autentisering, HTTPS/WSS (självsignerade eller anpassade certifikat), URL-datakällor, en JS SDK på servern (`wxprint.js`), ett Lodop-liknande skript-API, exempel på 8 backend-språk och ett funktionsgalleri med 23 kategorier; 21 gränssnittsspråk, mörka och ljusa teman samt inbyggd uppdateringskontroll. Från e-handelsfraktsedlar till finansiella kontoutdrag, från ett enda skrivbord till en utskriftsserver i LAN-et — ett enda paket klarar allt.

## Ladda ner

- [Dokumentation](https://www.oupula.com/wiki/wxprint.html)
- [Ladda ner](https://www.oupula.com/download/wxprint.html)
- [Ändringslogg](https://github.com/oupula/wxprint/releases)
- [Produkter](https://www.oupula.com/products.html)

## Onlineinstallation (rekommenderas) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Körningsberoende: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Manuell installation

- **wxprint-designer** → `wxprint-designer_*` packages ([Ladda ner](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Körningsberoende)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Innehåll
| Kapitel | Ämnen |
|---|---|
| Kapitel 1 Introduktion & snabbstart | Komponenter, funktioner, krav, installation, första utskrift |
| Kapitel 2 Arkitektur & driftsättningsformer | Tre former, renderingspipelines, jobbets livscykel, utmatningslager |
| Kapitel 3 Server, konfiguration & säkerhet | Headless-tjänst, registrering som systemtjänst, fältreferens för config.json, auth & TLS |
| Kapitel 4 HTTP-API-referens | Parametertabeller per slutpunkt, exempel på request/response, felkoder |
| Kapitel 5 WebSocket-protokoll & JS SDK | Fälttabeller för meddelanden/händelser, SDK-metodreferens, kodexempel |
| Kapitel 6 Skript-API-referens | Parametrar verb för verb, kompletta curl/JS-exempel |
| Kapitel 7 Mallformatsreferens | Elementfälttabeller, variabler & filter, skrivarkalibrering, en komplett mall |
| Kapitel 8 Utskriftsdesigner | Arbetsyta & element, egenskapspanel, bakgrundskalibrering, förhandsvisning & testutskrift |
| Kapitel 9 Tray & utskriftsförhandsvisning | Tray-meny, inställningsdialog, native förhandsvisningsfönster |
| Kapitel 10 Integrationsguide & kodexempel | Komplett kod för Python/Node/Java/Go/PHP/C#/Ruby, webbintegration |
| Kapitel 11 Felsökning | Vanliga frågor och kända problem |

---

© 2009–2026 Oupula Tech · Alla rättigheter förbehållna

[Produkter](https://www.oupula.com/products.html) · [Användarvillkor](https://www.oupula.com/terms.html) · [Integritetspolicy](https://www.oupula.com/privacy.html)
