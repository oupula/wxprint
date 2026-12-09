# WxPrint w pigułce

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint to międzyplatformowa usługa drukowania dla stron internetowych, zbudowana w całości w Rust i dostępna w systemach Windows, macOS i Linux. Strony internetowe przesyłają zadania przez WebSocket, a języki backendu (Java, Python, Go, PHP, Node.js, C#…) przez HTTP; usługa renderuje dokument po stronie serwera i steruje lokalną drukarką bezpośrednio — bez okna drukowania przeglądarki, bez wtyczek i bez zewnętrznego środowiska uruchomieniowego.

Dwa rodzaje szablonów pokrywają każdy scenariusz drukowania: **szablony nakładkowe (overlay)** rozmieszczają tekst, kody kreskowe, kody QR, tabele, obrazy i wykresy w fizycznych współrzędnych milimetrowych na formularzach zadrukowanych (dokładność 0,01 mm, ciągłe drukowanie partii, kopie w trzech egzemplarzach, niestandardowe wysokości papieru ciągłego), natomiast **szablony HTML** przyjmują pełny HTML+CSS ze składnią Twig, wstrzykują dane po stronie serwera i automatycznie dzielą dokument na strony — idealne dla raportów i dokumentów. Oba potoki generują wektorowy PDF, a podgląd, druk i eksport są identyczne piksel w piksel.

Jeden komponent, trzy formy: **program rezydentny w zasobniku** (domyślna forma na komputery biurowe — autostart, okno ustawień i natywne okno podglądu wydruku ze stronicowaniem, powiększaniem, milimetrową linijką oraz przełączaniem drukarki/papieru/orientacji), **serwer bezinterfejsowy** (`--install` rejestruje go w usługach systemd/launchd/Windows do wdrożenia nienadzorowanego) oraz **wizualny projektant** (import i kalibracja zeskanowanych teł, przeciąganie elementów, wiązanie zmiennych, podgląd z danymi przykładowymi, wydruk testowy).

Równie kompletne są bezpieczeństwo i integracja: uwierzytelnianie tokenem, HTTPS/WSS (certyfikaty self-signed lub własne), źródła danych URL, hostowane JS SDK (`wxprint.js`), API skryptowe w stylu Lodop, przykłady w 8 językach backendu i galeria funkcji w 23 kategoriach; 21 języków interfejsu, ciemny i jasny motyw oraz wbudowane sprawdzanie aktualizacji. Od listów przewozowych e-commerce po zestawienia finansowe, od pojedynczego komputera po serwer drukowania w sieci lokalnej — jeden pakiet załatwia wszystko.

## Pobierz

- [Dokumentacja](https://www.oupula.com/wiki/wxprint.html)
- [Pobierz](https://www.oupula.com/download/wxprint.html)
- [Dziennik zmian](https://github.com/oupula/wxprint/releases)
- [Produkty](https://www.oupula.com/products.html)

## Instalacja online (zalecana) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Zależność środowiska: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalacja ręczna

- **wxprint-designer** → `wxprint-designer_*` packages ([Pobierz](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Zależność środowiska)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Spis treści
| Rozdział | Tematy |
|---|---|
| Rozdział 1 Wprowadzenie i szybki start | Komponenty, funkcje, wymagania, instalacja, pierwszy wydruk |
| Rozdział 2 Architektura i formy wdrożenia | Trzy formy, potoki renderowania, cykl życia zadania, warstwa wyjścia |
| Rozdział 3 Serwer, konfiguracja i bezpieczeństwo | Usługa bezinterfejsowa, rejestracja usługi systemowej, opis pól config.json, uwierzytelnianie i TLS |
| Rozdział 4 Dokumentacja API HTTP | Tabele parametrów punktów końcowych, przykłady żądań/odpowiedzi, kody błędów |
| Rozdział 5 Protokół WebSocket i SDK JS | Tabele pól komunikatów/zdarzeń, dokumentacja metod SDK, przykłady kodu |
| Rozdział 6 Dokumentacja API skryptowego | Parametry poszczególnych czasowników, kompletne przykłady curl/JS |
| Rozdział 7 Dokumentacja formatu szablonu | Tabele pól elementów, zmienne i filtry, kalibracja drukarki, kompletny szablon |
| Rozdział 8 Projektant wydruków | Obszar roboczy i elementy, panel właściwości, kalibracja tła, podgląd i wydruk testowy |
| Rozdział 9 Zasobnik i podgląd wydruku | Menu zasobnika, okno ustawień, natywne okno podglądu |
| Rozdział 10 Przewodnik integracji i przykłady kodu | Kompletny kod dla Python/Node/Java/Go/PHP/C#/Ruby, integracja webowa |
| Rozdział 11 Rozwiązywanie problemów | FAQ i znane problemy |

---

© 2009–2026 Oupula Tech · Wszelkie prawa zastrzeżone

[Produkty](https://www.oupula.com/products.html) · [Regulamin](https://www.oupula.com/terms.html) · [Polityka prywatności](https://www.oupula.com/privacy.html)
