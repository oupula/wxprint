# WxPrint 簡介

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint 是一款跨平台 Web 列印服務元件，以純 Rust 打造，支援 Windows、macOS 與 Linux。網頁經 WebSocket、後端語言（Java/Python/Go/PHP/Node.js/C# 等）經 HTTP 提交模板與資料，伺服器端完成排版渲染並直接輸出到本機印表機——無需瀏覽器列印對話框、無需外掛、無需外部執行環境。

兩種模板涵蓋全部列印場景：**套印模板**以實體毫米座標在預印單據上精確套印文字、條碼、QR Code、表格、圖片與圖表（0.01mm 精度，批次連續出紙、三聯單、連續紙自訂頁高）；**HTML 模板**用 Twig 語法書寫完整 HTML+CSS，伺服器端代入資料自動分頁，適合報表與單據。兩條管線統一輸出向量 PDF，預覽、列印、匯出所見即所得。

元件三形態一體：**系統匣常駐**（桌面預設，開機自動啟動、設定對話框、原生列印預覽視窗——翻頁縮放、毫米標尺、換印表機/紙張/方向後出紙）、**無頭服務**（`--install` 一鍵註冊 systemd/launchd/Windows 服務，無人值守部署）、**視覺化設計器**（匯入掃描底圖校準、拖放元素綁定變數、範例資料即時預覽、測試列印）。

安全與整合同樣完備：token 驗證、HTTPS/WSS（自我簽署或自訂憑證）、URL 資料來源、JS SDK（`wxprint.js`）、Lodop 風格腳本 API、8 種後端語言範例與 23 類功能樣例；21 種介面語言、明暗主題、內建檢查更新。從電子面單到對帳報表，從本機列印到區域網路列印伺服器，一個安裝包全部搞定。

## 下載

- [幫助文檔](https://www.oupula.com/wiki/wxprint.html)
- [下載](https://www.oupula.com/download/wxprint.html)
- [更新日誌](https://github.com/oupula/wxprint/releases)
- [產品中心](https://www.oupula.com/products.html)

## 線上安裝（推薦） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- 相依元件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動安裝說明

- **wxprint-designer** → `wxprint-designer_*` packages ([下載](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (相依元件)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目錄
| 章節 | 內容 |
|---|---|
| 第 1 章 產品簡介與快速上手 | 元件構成、功能特性、系統需求、安裝、首次列印 |
| 第 2 章 架構與部署形態 | 三種部署形態、渲染管線、作業生命週期、輸出層 |
| 第 3 章 服務執行、設定與安全 | 無頭服務、系統服務註冊、config.json 欄位參考、驗證與 TLS |
| 第 4 章 HTTP API 參考 | 逐端點參數表、請求/回應範例、錯誤碼表 |
| 第 5 章 WebSocket 協定與 JS SDK | 訊息/事件欄位表、SDK 方法參考、程式碼範例 |
| 第 6 章 命令式腳本 API 參考 | 逐動詞參數表、curl/JS 完整範例 |
| 第 7 章 模板格式參考 | 逐元素欄位表、變數與過濾器、印表機校準、完整模板範例 |
| 第 8 章 列印設計器 | 畫布與元素、屬性面板、底圖校準、預覽與測試列印 |
| 第 9 章 系統匣與列印預覽 | 系統匣選單、設定對話框、原生預覽視窗 |
| 第 10 章 整合指南與程式碼範例 | Python/Node/Java/Go/PHP/C#/Ruby 等完整程式碼、網頁整合 |
| 第 11 章 常見問題 | FAQ 與已知問題 |

---

© 2009–2026 Oupula Tech · 版權所有

[產品中心](https://www.oupula.com/products.html) · [服務條款](https://www.oupula.com/terms.html) · [隱私政策](https://www.oupula.com/privacy.html)
