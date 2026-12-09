# WxPrint num relance

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

O WxPrint é um serviço de impressão web multiplataforma, construído inteiramente em Rust e disponível em Windows, macOS e Linux. As páginas web submetem por WebSocket e as linguagens de backend (Java, Python, Go, PHP, Node.js, C#…) por HTTP; o serviço renderiza no lado do servidor e comanda diretamente a impressora local — sem caixa de diálogo de impressão do navegador, sem plugin, sem runtime externo.

Dois tipos de modelo cobrem todos os cenários de impressão: os **modelos de sobreposição** colocam texto, códigos de barras, códigos QR, tabelas, imagens e gráficos em coordenadas físicas de milímetros sobre formulários pré-impressos (precisão de 0,01 mm, saída contínua em lote, cópias em triplicado, alturas personalizadas de papel contínuo), enquanto os **modelos HTML** aceitam HTML+CSS completo com sintaxe Twig, injetam os dados no servidor e paginam automaticamente para relatórios e documentos. Ambos os pipelines produzem PDF vetorial, e a pré-visualização, a impressão e a exportação são idênticas píxel a píxel.

Um componente, três formas: uma **bandeja residente** (a forma predefinida para o desktop — início automático, diálogo de configurações e uma janela nativa de pré-visualização de impressão com paginação, zoom, régua em milímetros e mudança de impressora/papel/orientação), um **servidor headless** (`--install` regista-o nos serviços systemd/launchd/Windows para implementação sem supervisão) e um **designer visual** (importar e calibrar fundos digitalizados, arrastar elementos, vincular variáveis, pré-visualizar com dados de exemplo, impressão de teste).

A segurança e a integração são igualmente completas: autenticação por token, HTTPS/WSS (certificados autoassinados ou personalizados), fontes de dados por URL, um SDK JS alojado (`wxprint.js`), uma API de script ao estilo Lodop, exemplos em 8 linguagens de backend e uma galeria de funcionalidades com 23 categorias; 21 idiomas de interface, temas escuro e claro e verificação de atualizações incorporada. Das guias de transporte do e-commerce aos extratos financeiros, de um único desktop a um servidor de impressão na LAN, um único pacote faz tudo.

## Baixar

- [Documentação](https://www.oupula.com/wiki/wxprint.html)
- [Baixar](https://www.oupula.com/download/wxprint.html)
- [Registro de alterações](https://github.com/oupula/wxprint/releases)
- [Produtos](https://www.oupula.com/products.html)

## Instalação online (recomendada) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Dependência de runtime: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Instalação manual

- **wxprint-designer** → `wxprint-designer_*` packages ([Baixar](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Dependência de runtime)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Índice
| Capítulo | Tópicos |
|---|---|
| Capítulo 1 Introdução e Início Rápido | Componentes, funcionalidades, requisitos, instalação, primeira impressão |
| Capítulo 2 Arquitetura e Formas de Implementação | As três formas, pipelines de renderização, ciclo de vida do trabalho, camada de saída |
| Capítulo 3 Servidor, Configuração e Segurança | Serviço headless, registo como serviço de sistema, referência dos campos do config.json, autenticação e TLS |
| Capítulo 4 Referência da API HTTP | Tabelas de parâmetros por endpoint, exemplos de pedido/resposta, códigos de erro |
| Capítulo 5 Protocolo WebSocket e SDK JS | Tabelas de campos de mensagens/eventos, referência dos métodos do SDK, exemplos de código |
| Capítulo 6 Referência da API de Script | Parâmetros verbo a verbo, exemplos completos curl/JS |
| Capítulo 7 Referência do Formato de Modelo | Tabelas de campos dos elementos, variáveis e filtros, calibração da impressora, um modelo completo |
| Capítulo 8 Designer de Impressão | Tela e elementos, painel de propriedades, calibração do fundo, pré-visualização e impressão de teste |
| Capítulo 9 Bandeja e Pré-visualização de Impressão | Menu da bandeja, diálogo de configurações, janela nativa de pré-visualização |
| Capítulo 10 Guia de Integração e Exemplos de Código | Código completo para Python/Node/Java/Go/PHP/C#/Ruby, integração web |
| Capítulo 11 Resolução de Problemas | FAQ e problemas conhecidos |

---

© 2009–2026 Oupula Tech · Todos os direitos reservados

[Produtos](https://www.oupula.com/products.html) · [Termos de serviço](https://www.oupula.com/terms.html) · [Política de privacidade](https://www.oupula.com/privacy.html)
