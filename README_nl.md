# WxPrint in het kort

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint is een platformonafhankelijke webafdrukservice, volledig in Rust gebouwd en beschikbaar op Windows, macOS en Linux. Webpagina's dienen in via WebSocket en backendtalen (Java, Python, Go, PHP, Node.js, C#…) via HTTP; de service rendert aan de serverzijde en stuurt de lokale printer rechtstreeks aan — geen browserafdrukdialoog, geen plug-in, geen externe runtime.

Twee soorten sjablonen dekken elk afdrukscenario: **overlay-sjablonen** plaatsen tekst, streepjescodes, QR-codes, tabellen, afbeeldingen en diagrammen op fysieke millimetercoördinaten op voorgedrukte formulieren (nauwkeurig tot 0,01 mm, batchgewijs doorlopende uitvoer, exemplaren in drievoud, eigen hoogtes voor doorlopend papier), terwijl **HTML-sjablonen** volledige HTML+CSS met Twig-syntax aannemen, de data aan de serverzijde injecteren en automatisch pagineren voor rapporten en documenten. Beide pijplijnen leveren vector-PDF, en voorbeeld, afdruk en export zijn pixel voor pixel identiek.

Eén component, drie vormen: een **residente tray** (de bureaubladstandaard — autostart, instellingendialoog en een native afdrukvoorbeeldvenster met paginering, zoom, millimeterlat en wisselen van printer/papier/oriëntatie), een **headless server** (`--install` registreert hem bij systemd/launchd/Windows-services voor onbeheerde inzet) en een **visuele designer** (achtergrondscans importeren en kalibreren, elementen slepen, variabelen koppelen, voorbeeld met voorbeelddata, testafdruk).

Beveiliging en integratie zijn even compleet: token-authenticatie, HTTPS/WSS (zelfondertekend of eigen certificaten), URL-databronnen, een door de server gehoste JS SDK (`wxprint.js`), een script-API in Lodop-stijl, voorbeelden in 8 backendtalen en een functiegalerij met 23 categorieën; 21 interfacetalen, donkere en lichte thema's en ingebouwde updatecontroles. Van e-commerce-vrachtbrieven tot financiële overzichten, van één bureaublad tot een LAN-afdrukserver: één pakket doet het allemaal.

## Downloaden

- [Documentatie](https://www.oupula.com/wiki/wxprint.html)
- [Downloaden](https://www.oupula.com/download/wxprint.html)
- [Wijzigingslog](https://github.com/oupula/wxprint/releases)
- [Producten](https://www.oupula.com/products.html)

## Online installeren (aanbevolen) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Runtime-afhankelijkheid: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Handmatige installatie

- **wxprint-designer** → `wxprint-designer_*` packages ([Downloaden](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Runtime-afhankelijkheid)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Inhoudsopgave
| Hoofdstuk | Onderwerpen |
|---|---|
| Hoofdstuk 1 Inleiding & snelstart | Componenten, functies, vereisten, installatie, eerste afdruk |
| Hoofdstuk 2 Architectuur & implementatievormen | Drie vormen, renderpijplijnen, levenscyclus van taken, uitvoerlaag |
| Hoofdstuk 3 Server, configuratie & beveiliging | Headless service, registratie als systeemservice, veldreferentie van config.json, auth & TLS |
| Hoofdstuk 4 HTTP-API-referentie | Parametertabellen per endpoint, voorbeelden van verzoek/antwoord, foutcodes |
| Hoofdstuk 5 WebSocket-protocol & JS SDK | Veldtabellen voor berichten/gebeurtenissen, SDK-methode-referentie, codevoorbeelden |
| Hoofdstuk 6 Script-API-referentie | Parameters per commando, complete curl/JS-voorbeelden |
| Hoofdstuk 7 Sjabloonformaat-referentie | Elementveldtabellen, variabelen & filters, printerkalibratie, een compleet sjabloon |
| Hoofdstuk 8 Afdrukdesigner | Canvas & elementen, eigenschappenpaneel, achtergrondkalibratie, voorbeeld & testafdruk |
| Hoofdstuk 9 Tray & afdrukvoorbeeld | Traymenu, instellingendialoog, native voorbeeldvenster |
| Hoofdstuk 10 Integratiegids & codevoorbeelden | Volledige code voor Python/Node/Java/Go/PHP/C#/Ruby, web-integratie |
| Hoofdstuk 11 Problemen oplossen | Veelgestelde vragen en bekende problemen |

---

© 2009–2026 Oupula Tech · Alle rechten voorbehouden

[Producten](https://www.oupula.com/products.html) · [Servicevoorwaarden](https://www.oupula.com/terms.html) · [Privacybeleid](https://www.oupula.com/privacy.html)
