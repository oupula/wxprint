# WxPrint en bref

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint est un service d'impression web multiplateforme entièrement écrit en Rust, disponible sur Windows, macOS et Linux. Les pages web soumettent via WebSocket et les langages backend (Java, Python, Go, PHP, Node.js, C#…) via HTTP ; le service génère le rendu côté serveur et pilote directement l'imprimante locale — pas de boîte de dialogue d'impression du navigateur, pas de plugin, pas de runtime externe.

Deux types de modèles couvrent tous les scénarios d'impression : les **modèles de surimpression** placent du texte, des codes-barres, des codes QR, des tableaux, des images et des graphiques à des coordonnées physiques en millimètres sur des formulaires pré-imprimés (précision de 0,01 mm, sortie continue par lots, exemplaires en liasse, hauteurs de papier continu personnalisées), tandis que les **modèles HTML** acceptent du HTML+CSS complet avec la syntaxe Twig, injectent les données côté serveur et paginent automatiquement pour les rapports et documents. Les deux pipelines produisent du PDF vectoriel, et aperçu, impression et export sont identiques au pixel près.

Un composant, trois formes : un **programme résident en zone de notification** (la forme par défaut pour le poste de travail — démarrage automatique, boîte de dialogue de paramètres et fenêtre native d'aperçu d'impression avec pagination, zoom, règle graduée en millimètres et changement d'imprimante/de papier/d'orientation), un **serveur headless** (`--install` l'enregistre auprès de systemd/launchd/services Windows pour un déploiement sans surveillance) et un **concepteur visuel** (importez et étalonnez des fonds scannés, glissez-déposez des éléments, liez des variables, prévisualisez avec des données d'exemple, imprimez un test).

La sécurité et l'intégration sont tout aussi complètes : authentification par token, HTTPS/WSS (certificats auto-signés ou personnalisés), sources de données par URL, un SDK JS hébergé (`wxprint.js`), une API script façon Lodop, des exemples en 8 langages backend et une galerie de fonctionnalités en 23 catégories ; 21 langues d'interface, thèmes sombre et clair, et vérification de mises à jour intégrée. Des lettres de transport e-commerce aux relevés financiers, d'un poste de travail isolé à un serveur d'impression de réseau local, un seul paquet fait tout.

## Télécharger

- [Documentation](https://www.oupula.com/wiki/wxprint.html)
- [Télécharger](https://www.oupula.com/download/wxprint.html)
- [Journal des modifications](https://github.com/oupula/wxprint/releases)
- [Produits](https://www.oupula.com/products.html)

## Installation en ligne (recommandée) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Composant dépendant: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Installation manuelle

- **wxprint-designer** → `wxprint-designer_*` packages ([Télécharger](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Composant dépendant)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Sommaire
| Chapitre | Sujets |
|---|---|
| Chapitre 1 Introduction et démarrage rapide | Composants, fonctionnalités, prérequis, installation, première impression |
| Chapitre 2 Architecture et formes de déploiement | Trois formes, pipelines de rendu, cycle de vie des tâches, couche de sortie |
| Chapitre 3 Serveur, configuration et sécurité | Service headless, enregistrement en service système, référence des champs de config.json, authentification et TLS |
| Chapitre 4 Référence de l'API HTTP | Tableaux de paramètres par point de terminaison, exemples de requête/réponse, codes d'erreur |
| Chapitre 5 Protocole WebSocket et SDK JS | Tableaux des champs de messages/événements, référence des méthodes du SDK, exemples de code |
| Chapitre 6 Référence de l'API script | Paramètres verbe par verbe, exemples complets curl/JS |
| Chapitre 7 Référence du format des modèles | Tableaux des champs d'éléments, variables et filtres, étalonnage des imprimantes, un modèle complet |
| Chapitre 8 Concepteur d'impression | Canevas et éléments, panneau de propriétés, étalonnage du fond, aperçu et impression de test |
| Chapitre 9 Zone de notification et aperçu d'impression | Menu de la zone de notification, boîte de dialogue des paramètres, fenêtre d'aperçu native |
| Chapitre 10 Guide d'intégration et exemples de code | Code complet pour Python/Node/Java/Go/PHP/C#/Ruby, intégration web |
| Chapitre 11 Dépannage | FAQ et problèmes connus |

---

© 2009–2026 Oupula Tech · Tous droits réservés

[Produits](https://www.oupula.com/products.html) · [Conditions d'utilisation](https://www.oupula.com/terms.html) · [Politique de confidentialité](https://www.oupula.com/privacy.html)
