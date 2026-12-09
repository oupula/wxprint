# WxPrint 한눈에 보기

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint은 전체가 Rust로 작성된 크로스 플랫폼 웹 인쇄 서비스로, Windows, macOS, Linux에서 사용할 수 있습니다. 웹 페이지는 WebSocket으로, 백엔드 언어(Java, Python, Go, PHP, Node.js, C# 등)는 HTTP로 제출하며, 서비스가 서버 측에서 렌더링해 로컬 프린터를 직접 구동합니다 — 브라우저 인쇄 대화상자도, 플러그인도, 외부 런타임도 필요 없습니다.

두 가지 템플릿 종류가 모든 인쇄 시나리오를 포괄합니다. **오버레이 템플릿**은 텍스트, 바코드, QR 코드, 표, 이미지, 차트를 실제 밀리미터 좌표에 배치해 미리 인쇄된 양식 위에 찍습니다(0.01mm 정밀도, 배치 연속 출력, 3단 부수, 사용자 정의 연속 용지 높이). **HTML 템플릿**은 Twig 문법의 완전한 HTML+CSS를 받아 서버 측에서 데이터를 주입하고 보고서와 문서를 위해 자동으로 페이지를 나눕니다. 두 파이프라인 모두 벡터 PDF를 생성하며, 미리보기, 인쇄, 내보내기가 픽셀 단위까지 동일합니다.

하나의 컴포넌트, 세 가지 형태: **상주 트레이**(데스크톱 기본 — 자동 시작, 설정 대화상자, 페이지 이동/확대/축소/밀리미터 눈금자/프린터·용지·방향 전환을 갖춘 네이티브 인쇄 미리보기 창), **헤드리스 서버**(`--install`로 systemd/launchd/Windows 서비스에 등록해 무인 배포), 그리고 **시각적 디자이너**(스캔 배경 가져오기와 보정, 요소 드래그, 변수 바인딩, 샘플 데이터 미리보기, 테스트 인쇄).

보안과 연동도 빈틈없습니다: 토큰 인증, HTTPS/WSS(자체 서명 또는 사용자 지정 인증서), URL 데이터 소스, 호스팅되는 JS SDK(`wxprint.js`), Lodop 스타일 스크립트 API, 8개 백엔드 언어 예제, 23개 카테고리 기능 갤러리. 여기에 21개 인터페이스 언어, 다크/라이트 테마, 내장 업데이트 확인까지 갖췄습니다. 전자상거래 운송장에서 재무제표까지, 단일 데스크톱에서 LAN 인쇄 서버까지, 하나의 패키지가 전부 처리합니다.

## 다운로드

- [문서](https://www.oupula.com/wiki/wxprint.html)
- [다운로드](https://www.oupula.com/download/wxprint.html)
- [변경 로그](https://github.com/oupula/wxprint/releases)
- [제품](https://www.oupula.com/products.html)

## 온라인 설치 (권장) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- 런타임 의존성 구성 요소: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## 수동 설치 방법

- **wxprint-designer** → `wxprint-designer_*` packages ([다운로드](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (런타임 의존성 구성 요소)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## 목차
| 장 | 주제 |
|---|---|
| 제1장 소개 및 빠른 시작 | 구성 요소, 기능, 요구 사항, 설치, 첫 인쇄 |
| 제2장 아키텍처 및 배포 형태 | 세 가지 형태, 렌더링 파이프라인, 작업 수명 주기, 출력 계층 |
| 제3장 서버, 설정 및 보안 | 헤드리스 서비스, 시스템 서비스 등록, config.json 필드 레퍼런스, 인증 및 TLS |
| 제4장 HTTP API 레퍼런스 | 엔드포인트별 파라미터 표, 요청/응답 예제, 오류 코드 |
| 제5장 WebSocket 프로토콜 및 JS SDK | 메시지/이벤트 필드 표, SDK 메서드 레퍼런스, 코드 샘플 |
| 제6장 스크립트 API 레퍼런스 | 동사별 파라미터, 완전한 curl/JS 샘플 |
| 제7장 템플릿 형식 레퍼런스 | 요소 필드 표, 변수 및 필터, 프린터 보정, 완전한 템플릿 예제 |
| 제8장 인쇄 디자이너 | 캔버스와 요소, 속성 패널, 배경 보정, 미리보기 및 테스트 인쇄 |
| 제9장 트레이 및 인쇄 미리보기 | 트레이 메뉴, 설정 대화상자, 네이티브 미리보기 창 |
| 제10장 연동 가이드 및 코드 샘플 | Python/Node/Java/Go/PHP/C#/Ruby 완전한 코드, 웹 연동 |
| 제11장 문제 해결 | FAQ 및 알려진 문제 |

---

© 2009–2026 Oupula Tech · 모든 권리 보유

[제품](https://www.oupula.com/products.html) · [서비스 약관](https://www.oupula.com/terms.html) · [개인정보 보호정책](https://www.oupula.com/privacy.html)
