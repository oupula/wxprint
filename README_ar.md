# WxPrint في لمحة

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint خدمة طباعة ويب عبر المنصات مكتوبة بالكامل بلغة Rust، وتعمل على Windows وmacOS وLinux. ترسل صفحات الويب عبر WebSocket، واللغات الخلفية (Java وPython وGo وPHP وNode.js وC#…) عبر HTTP؛ فتصيّر الخدمة على جانب الخادم وتقود الطابعة المحلية مباشرة — بلا مربع حوار طباعة المتصفح، وبلا إضافة، وبلا بيئة تشغيل خارجية.

نوعان من القوالب يغطيان كل سيناريو طباعة: **قوالب التراكب** تضع النصوص والرموز الشريطية ورموز QR والجداول والصور والرسوم البيانية عند إحداثيات مليمترية فيزيائية على نماذج مطبوعة مسبقًا (دقة 0.01mm، وإخراج دفعات متصل، ونسخ ثلاثية الأصل، وارتفاعات ورق متصل مخصصة)، بينما تقبل **قوالب HTML** صياغة HTML+CSS كاملة مع Twig، وتحقن البيانات على جانب الخادم، وتقسّم الصفحات تلقائيًا للتقارير والمستندات. ينتج المساران PDF متجهيًا، والمعاينة والطباعة والتصدير متطابقة بكسلًا ببكسل.

مكوّن واحد بثلاث صور: **شريط مقيم** (الخيار الافتراضي لسطح المكتب — بدء تلقائي، ومربع حوار إعدادات، ونافذة معاينة طباعة أصلية مع تنقّل الصفحات والتكبير ومسطرة بالمليمترات وتبديل الطابعة/الورقة/الاتجاه)، و**خادم بلا واجهة** (`--install` يسجّله لدى خدمات systemd/launchd/Windows للنشر بلا إشراف)، و**مصمم مرئي** (استورد مسحات الخلفية وعايرها، واسحب العناصر، واربط المتغيرات، وعاين ببيانات نموذجية، واطبع تجريبيًا).

الأمان والتكامل مكتملان بالمثل: مصادقة token، وHTTPS/WSS (شهادات موقعة ذاتيًا أو مخصصة)، ومصادر بيانات URL، وJS SDK مستضاف (`wxprint.js`)، وواجهة سكربت على طراز Lodop، وأمثلة بثماني لغات خلفية، ومعرض مزايا من 23 فئة؛ و21 لغة واجهة، وسمتان داكنة وفاتحة، والتحقق من التحديثات مدمج. من بوالص التجارة الإلكترونية إلى كشوف الحسابات المالية، ومن سطح مكتب واحد إلى خادم طباعة على الشبكة المحلية — حزمة واحدة تفعل كل ذلك.

## تحميل

- [التوثيق](https://www.oupula.com/wiki/wxprint.html)
- [تحميل](https://www.oupula.com/download/wxprint.html)
- [سجل التغييرات](https://github.com/oupula/wxprint/releases)
- [المنتجات](https://www.oupula.com/products.html)

## التثبيت عبر الإنترنت (مستحسن) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- مكوّن تابع: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## دليل التثبيت اليدوي

- **wxprint-designer** → `wxprint-designer_*` packages ([تحميل](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (مكوّن تابع)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## المحتويات
| الفصل | المواضيع |
|---|---|
| الفصل 1: المقدمة والبدء السريع | المكوّنات، المزايا، المتطلبات، التثبيت، أول طباعة |
| الفصل 2: البنية وصور النشر | الصور الثلاث، مسارات التصيير، دورة حياة المهمة، طبقة المخرجات |
| الفصل 3: الخادم والإعداد والأمان | الخدمة بلا واجهة، تسجيل خدمة النظام، مرجع حقول config.json، المصادقة وTLS |
| الفصل 4: مرجع واجهة HTTP | جداول معاملات لكل نقطة نهاية، أمثلة طلب/استجابة، رموز الأخطاء |
| الفصل 5: بروتوكول WebSocket وJS SDK | جداول حقول الرسائل/الأحداث، مرجع دوال SDK، نماذج شيفرة |
| الفصل 6: مرجع واجهة السكربت | معاملات الأفعال واحدًا واحدًا، نماذج curl/JS كاملة |
| الفصل 7: مرجع صيغة القوالب | جداول حقول العناصر، المتغيرات والمرشحات، معايرة الطابعة، قالب كامل |
| الفصل 8: مصمم الطباعة | اللوحة والعناصر، لوحة الخصائص، معايرة الخلفية، المعاينة والطباعة التجريبية |
| الفصل 9: الشريط ومعاينة الطباعة | قائمة الشريط، مربع حوار الإعدادات، نافذة المعاينة الأصلية |
| الفصل 10: دليل التكامل ونماذج الشيفرة | شيفرة كاملة لـ Python/Node/Java/Go/PHP/C#/Ruby، تكامل الويب |
| الفصل 11: استكشاف الأخطاء | الأسئلة الشائعة والمشكلات المعروفة |

---

© 2009–2026 Oupula Tech · جميع الحقوق محفوظة

[المنتجات](https://www.oupula.com/products.html) · [شروط الخدمة](https://www.oupula.com/terms.html) · [سياسة الخصوصية](https://www.oupula.com/privacy.html)
