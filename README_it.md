# WxPrint in sintesi

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint è un servizio di stampa web multipiattaforma scritto interamente in Rust, disponibile su Windows, macOS e Linux. Le pagine web inviano via WebSocket e i linguaggi backend (Java, Python, Go, PHP, Node.js, C#…) via HTTP; il servizio genera il documento lato server e pilota direttamente la stampante locale — niente finestra di stampa del browser, niente plugin, nessun runtime esterno.

Due tipi di modello coprono ogni scenario di stampa: i **modelli overlay** posizionano testo, codici a barre, QR code, tabelle, immagini e grafici a coordinate in millimetri fisici su moduli prestampati (precisione di 0,01 mm, uscita batch continua, copie in triplice copia, altezze personalizzate per la carta continua), mentre i **modelli HTML** accettano HTML+CSS completo con sintassi Twig, iniettano i dati lato server e paginano automaticamente per report e documenti. Entrambe le pipeline producono PDF vettoriale, e anteprima, stampa ed esportazione sono identiche pixel per pixel.

Un componente, tre forme: una **tray residente** (la predefinita per il desktop — avvio automatico, finestra di dialogo delle impostazioni e una finestra nativa di anteprima di stampa con sfoglio pagine, zoom, righello millimetrato e cambio di stampante/carta/orientamento), un **server headless** (`--install` lo registra presso systemd/launchd/servizi Windows per una distribuzione senza supervisione) e un **designer visuale** (importa e calibra sfondi scansionati, trascina elementi, associa variabili, anteprima con dati di esempio, stampa di prova).

Sicurezza e integrazione sono altrettanto complete: autenticazione con token, HTTPS/WSS (certificati autofirmati o personalizzati), sorgenti dati via URL, un SDK JS distribuito dal server (`wxprint.js`), una script API in stile Lodop, esempi in 8 linguaggi backend e una galleria delle funzionalità a 23 categorie; 21 lingue per l'interfaccia, temi scuro e chiaro e verifiche di aggiornamento integrate. Dalle lettere di vettura dell'e-commerce agli estratti conto finanziari, da un singolo desktop a un server di stampa in LAN, un solo pacchetto fa tutto.

## Scarica

- [Documentazione](https://www.oupula.com/wiki/wxprint.html)
- [Scarica](https://www.oupula.com/download/wxprint.html)
- [Registro modifiche](https://github.com/oupula/wxprint/releases)
- [Prodotti](https://www.oupula.com/products.html)

## Installazione online (consigliata) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Dipendenza runtime: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installazione manuale

- **wxprint-designer** → `wxprint-designer_*` packages ([Scarica](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Dipendenza runtime)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Sommario
| Capitolo | Argomenti |
|---|---|
| Capitolo 1 Introduzione e guida rapida | Componenti, funzionalità, requisiti, installazione, prima stampa |
| Capitolo 2 Architettura e forme di distribuzione | Le tre forme, pipeline di rendering, ciclo di vita dei lavori, livello di uscita |
| Capitolo 3 Server, configurazione e sicurezza | Servizio headless, registrazione come servizio di sistema, riferimento dei campi di config.json, autenticazione e TLS |
| Capitolo 4 Riferimento dell'API HTTP | Tabelle dei parametri per endpoint, esempi di richiesta/risposta, codici di errore |
| Capitolo 5 Protocollo WebSocket e SDK JS | Tabelle dei campi di messaggi/eventi, riferimento dei metodi dell'SDK, esempi di codice |
| Capitolo 6 Riferimento della script API | Parametri verbo per verbo, esempi completi curl/JS |
| Capitolo 7 Riferimento del formato dei modelli | Tabelle dei campi degli elementi, variabili e filtri, calibrazione della stampante, un modello completo |
| Capitolo 8 Designer di stampa | Area di disegno ed elementi, pannello delle proprietà, calibrazione dello sfondo, anteprima e stampa di prova |
| Capitolo 9 Tray e anteprima di stampa | Menu della tray, finestra di dialogo delle impostazioni, finestra nativa di anteprima |
| Capitolo 10 Guida all'integrazione ed esempi di codice | Codice completo per Python/Node/Java/Go/PHP/C#/Ruby, integrazione web |
| Capitolo 11 Risoluzione dei problemi | FAQ e problemi noti |

---

© 2009–2026 Oupula Tech · Tutti i diritti riservati

[Prodotti](https://www.oupula.com/products.html) · [Termini di servizio](https://www.oupula.com/terms.html) · [Privacy](https://www.oupula.com/privacy.html)
