# WxPrint 早わかり

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint は Windows / macOS / Linux で利用できる、すべて Rust で実装されたクロスプラットフォーム Web 印刷サービスです。Web ページは WebSocket 経由で、バックエンド言語（Java、Python、Go、PHP、Node.js、C# など）は HTTP 経由で送信します。サービスがサーバー側でレンダリングし、ローカルプリンターを直接駆動します。ブラウザーの印刷ダイアログも、プラグインも、外部ランタイムも不要です。

2 種類のテンプレートがあらゆる印刷シナリオをカバーします。**オーバーレイテンプレート**は、テキスト・バーコード・QR コード・表・画像・チャートを物理ミリメートル座標で印刷済み帳票の上に配置します（0.01mm 精度、バッチ連続出力、三連複写、カスタム連続用紙の高さに対応）。**HTML テンプレート**は Twig 構文付きの完全な HTML+CSS を受け取り、サーバー側でデータを注入して自動ページ分割し、レポートやドキュメントに対応します。どちらのパイプラインもベクター PDF を出力し、プレビュー・印刷・エクスポートはピクセル単位で一致します。

1 つのコンポーネント、3 つの形態：**常駐トレイ**（デスクトップ標準——自動起動、設定ダイアログ、ページ送り・ズーム・ミリメートル定規・プリンター／用紙／向き切り替えを備えたネイティブ印刷プレビューウィンドウ）、**ヘッドレスサーバー**（`--install` で systemd/launchd/Windows サービスに登録し無人デプロイ）、そして**ビジュアルデザイナー**（スキャン背景の取り込みとキャリブレーション、要素のドラッグ、変数バインド、サンプルデータでのプレビュー、テスト印刷）。

セキュリティと統合も同様に完備しています：トークン認証、HTTPS/WSS（自己署名またはカスタム証明書）、URL データソース、ホスト付き JS SDK（`wxprint.js`）、Lodop 流スクリプト API、8 つのバックエンド言語のサンプル、23 カテゴリーの機能ギャラリー、21 のインターフェース言語、ダーク／ライトテーマ、内蔵更新チェック。EC の運送状から財務明細まで、単一デスクトップから LAN 印刷サーバーまで、1 つのパッケージでこなせます。

## ダウンロード

- [ドキュメント](https://www.oupula.com/wiki/wxprint.html)
- [ダウンロード](https://www.oupula.com/download/wxprint.html)
- [変更履歴](https://github.com/oupula/wxprint/releases)
- [製品](https://www.oupula.com/products.html)

## オンラインインストール（推奨） — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- ランタイム依存コンポーネント: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 手動インストール手順

- **wxprint-designer** → `wxprint-designer_*` packages ([ダウンロード](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (ランタイム依存コンポーネント)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 目次
| 章 | トピック |
|---|---|
| 第 1 章 はじめにとクイックスタート | 構成要素、機能、要件、インストール、最初の印刷 |
| 第 2 章 アーキテクチャとデプロイ形態 | 3 つの形態、レンダリングパイプライン、ジョブのライフサイクル、出力層 |
| 第 3 章 サーバー・設定・セキュリティ | ヘッドレスサービス、システムサービス登録、config.json フィールドリファレンス、認証と TLS |
| 第 4 章 HTTP API リファレンス | エンドポイントごとのパラメーターテーブル、リクエスト／レスポンス例、エラーコード |
| 第 5 章 WebSocket プロトコルと JS SDK | メッセージ／イベントのフィールド表、SDK メソッドリファレンス、コードサンプル |
| 第 6 章 スクリプト API リファレンス | 動詞ごとのパラメーター、完全な curl/JS サンプル |
| 第 7 章 テンプレート形式リファレンス | 要素フィールド表、変数とフィルター、プリンターキャリブレーション、完全なテンプレート |
| 第 8 章 印刷デザイナー | キャンバスと要素、プロパティパネル、背景のキャリブレーション、プレビューとテスト印刷 |
| 第 9 章 トレイと印刷プレビュー | トレイメニュー、設定ダイアログ、ネイティブプレビューウィンドウ |
| 第 10 章 統合ガイドとコードサンプル | Python/Node/Java/Go/PHP/C#/Ruby の完全なコード、Web 統合 |
| 第 11 章 トラブルシューティング | FAQ と既知の問題 |

---

© 2009–2026 Oupula Tech · 著作権所有

[製品](https://www.oupula.com/products.html) · [利用規約](https://www.oupula.com/terms.html) · [プライバシーポリシー](https://www.oupula.com/privacy.html)
