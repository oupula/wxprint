# WxPrint 简介

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint 是一款跨平台 Web 打印服务组件，以纯 Rust 打造，支持 Windows、macOS 与 Linux。网页经 WebSocket、后端语言（Java/Python/Go/PHP/Node.js/C# 等）经 HTTP 提交模板与数据，服务端完成排版渲染并直接输出到本机打印机——无需浏览器打印对话框、无需插件、无需外部运行时。

两种模板覆盖全部打印场景：**套打模板**以物理毫米坐标在预印单据上精确套印文本、条码、二维码、表格、图片与图表（0.01mm 精度，批量连续出纸、三联单、连续纸自定义页高）；**HTML 模板**用 Twig 语法书写完整 HTML+CSS，服务端代入数据自动分页，适合报表与单据。两条管线统一输出矢量 PDF，预览、打印、导出所见即所得。

组件三形态一体：**托盘常驻**（桌面默认，开机自启、设置对话框、原生打印预览窗口——翻页缩放、毫米标尺、换打印机/纸张/方向后出纸）、**无头服务**（`--install` 一键注册 systemd/launchd/Windows 服务，无人值守部署）、**可视化设计器**（导入扫描底图校准、拖放元素绑定变量、示例数据实时预览、测试打印）。

安全与集成同样完备：token 鉴权、HTTPS/WSS（自签或自定义证书）、URL 数据源、JS SDK（`wxprint.js`）、Lodop 风格脚本 API、8 种后端语言示例与 23 类功能样例；21 种界面语言、明暗主题、内置检查更新。从电子面单到对账报表，从本机打印到局域网打印服务器，一个安装包全部搞定。

## 下载

- [帮助文档](https://www.oupula.com/wiki/wxprint.html)
- [下载](https://www.oupula.com/download/wxprint.html)
- [更新日志](https://github.com/oupula/wxprint/releases)
- [产品中心](https://www.oupula.com/products.html)

## 在线安装（推荐） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- 依赖组件: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手动安装说明

- **wxprint-designer** → `wxprint-designer_*` packages ([下载](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (依赖组件)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目录
| 章节 | 内容 |
|---|---|
| 第 1 章 产品简介与快速上手 | 组件构成、功能特性、系统要求、安装、首次打印 |
| 第 2 章 架构与部署形态 | 三种部署形态、渲染管线、作业生命周期、输出层 |
| 第 3 章 服务运行、配置与安全 | 无头服务、系统服务注册、config.json 字段参考、鉴权与 TLS |
| 第 4 章 HTTP API 参考 | 逐端点参数表、请求/响应示例、错误码表 |
| 第 5 章 WebSocket 协议与 JS SDK | 消息/事件字段表、SDK 方法参考、代码样例 |
| 第 6 章 命令式脚本 API 参考 | 逐动词参数表、curl/JS 完整样例 |
| 第 7 章 模板格式参考 | 逐元素字段表、变量与过滤器、打印机校准、完整模板示例 |
| 第 8 章 打印设计器 | 画布与元素、属性面板、底图校准、预览与测试打印 |
| 第 9 章 托盘与打印预览 | 托盘菜单、设置对话框、原生预览窗口 |
| 第 10 章 集成指南与代码样例 | Python/Node/Java/Go/PHP/C#/Ruby 等完整代码、网页集成 |
| 第 11 章 常见问题 | FAQ 与已知问题 |

---

© 2009–2026 Oupula Tech · 版权所有

[产品中心](https://www.oupula.com/products.html) · [服务条款](https://www.oupula.com/terms.html) · [隐私政策](https://www.oupula.com/privacy.html)
