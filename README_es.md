# WxPrint de un vistazo

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint es un servicio de impresión web multiplataforma construido íntegramente en Rust, disponible en Windows, macOS y Linux. Las páginas web envían por WebSocket y los lenguajes de backend (Java, Python, Go, PHP, Node.js, C#…) por HTTP; el servicio renderiza en el servidor y maneja la impresora local directamente — sin el diálogo de impresión del navegador, sin plugins y sin runtimes externos.

Dos tipos de plantilla cubren todo escenario de impresión: las **plantillas de superposición** colocan texto, códigos de barras, códigos QR, tablas, imágenes y gráficos en coordenadas físicas de milímetros sobre formularios preimpresos (precisión de 0,01mm, salida continua por lotes, copias por triplicado, alturas personalizadas de papel continuo), mientras que las **plantillas HTML** aceptan HTML+CSS completo con sintaxis Twig, inyectan los datos en el servidor y paginan automáticamente para informes y documentos. Ambos pipelines generan PDF vectorial, y la vista previa, la impresión y la exportación son idénticas píxel a píxel.

Un componente, tres formas: una **bandeja residente** (la opción de escritorio por defecto — autoarranque, diálogo de configuración y una ventana nativa de vista previa de impresión con paginación, zoom, regla en milímetros y conmutación de impresora/papel/orientación), un **servidor sin interfaz** (`--install` lo registra en systemd/launchd/servicios de Windows para despliegue desatendido) y un **diseñador visual** (importe y calibre fondos escaneados, arrastre elementos, enlace variables, previsualice con datos de muestra, imprima de prueba).

La seguridad y la integración son igual de completas: autenticación por token, HTTPS/WSS (certificados autofirmados o propios), fuentes de datos por URL, un SDK de JS alojado (`wxprint.js`), una API de script al estilo Lodop, ejemplos en 8 lenguajes de backend y una galería de funcionalidades de 23 categorías; 21 idiomas de interfaz, temas oscuro y claro, y comprobación de actualizaciones integrada. Desde las guías del comercio electrónico hasta los estados financieros, de un solo escritorio a un servidor de impresión en la LAN, un único paquete lo hace todo.

## Descargar

- [Documentación](https://www.oupula.com/wiki/wxprint.html)
- [Descargar](https://www.oupula.com/download/wxprint.html)
- [Registro de cambios](https://github.com/oupula/wxprint/releases)
- [Productos](https://www.oupula.com/products.html)

## Instalación en línea (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Componente dependiente: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalación manual

- **wxprint-designer** → `wxprint-designer_*` packages ([Descargar](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Componente dependiente)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Contenido
| Capítulo | Temas |
|---|---|
| Capítulo 1 Introducción e inicio rápido | Componentes, funcionalidades, requisitos, instalación, primera impresión |
| Capítulo 2 Arquitectura y formas de despliegue | Las tres formas, pipelines de renderizado, ciclo de vida del trabajo, capa de salida |
| Capítulo 3 Servidor, configuración y seguridad | Servicio sin interfaz, registro como servicio del sistema, referencia de campos de config.json, autenticación y TLS |
| Capítulo 4 Referencia de la API HTTP | Tablas de parámetros por punto final, ejemplos de petición/respuesta, códigos de error |
| Capítulo 5 Protocolo WebSocket y SDK de JS | Tablas de campos de mensajes/eventos, referencia de métodos del SDK, ejemplos de código |
| Capítulo 6 Referencia de la API de script | Parámetros verbo a verbo, ejemplos completos de curl/JS |
| Capítulo 7 Referencia del formato de plantilla | Tablas de campos de elementos, variables y filtros, calibración de impresora, una plantilla completa |
| Capítulo 8 Diseñador de impresión | Lienzo y elementos, panel de propiedades, calibración del fondo, vista previa e impresión de prueba |
| Capítulo 9 Bandeja y vista previa de impresión | Menú de la bandeja, diálogo de configuración, ventana nativa de vista previa |
| Capítulo 10 Guía de integración y ejemplos de código | Código completo para Python/Node/Java/Go/PHP/C#/Ruby, integración web |
| Capítulo 11 Resolución de problemas | Preguntas frecuentes y problemas conocidos |

---

© 2009–2026 Oupula Tech · Todos los derechos reservados

[Productos](https://www.oupula.com/products.html) · [Términos de servicio](https://www.oupula.com/terms.html) · [Política de privacidad](https://www.oupula.com/privacy.html)
