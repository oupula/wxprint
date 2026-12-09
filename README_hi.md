# WxPrint एक नज़र में

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint पूरी तरह Rust में बनी, Windows, macOS और Linux पर उपलब्ध क्रॉस-प्लेटफ़ॉर्म वेब प्रिंट सेवा है। वेब पेज WebSocket पर और बैकएंड भाषाएँ (Java, Python, Go, PHP, Node.js, C#…) HTTP पर सबमिट करती हैं; सेवा सर्वर-साइड रेंडर करके स्थानीय प्रिंटर सीधे चलाती है — न ब्राउज़र का प्रिंट डायलॉग, न प्लगइन, न बाहरी रनटाइम।

दो तरह के टेम्पलेट हर प्रिंटिंग परिदृश्य को कवर करते हैं: **ओवरले टेम्पलेट** टेक्स्ट, बारकोड, QR कोड, टेबल, इमेज और चार्ट को भौतिक मिलीमीटर निर्देशांक पर प्री-प्रिंटेड फ़ॉर्म पर रखते हैं (0.01mm परिशुद्धता, बैच कंटिन्यूअस आउटपुट, त्रिपल कॉपियाँ, कस्टम कंटिन्यूअस-कागज़ ऊँचाइयाँ), जबकि **HTML टेम्पलेट** Twig सिंटैक्स के साथ पूरा HTML+CSS लेते हैं, डेटा सर्वर-साइड इंजेक्ट करते हैं और रिपोर्ट-दस्तावेज़ों के लिए अपने आप पेजिंग करते हैं। दोनों पाइपलाइन वेक्टर PDF उत्पन्न करती हैं, और पूर्वावलोकन, प्रिंट व निर्यात पिक्सल-दर-पिक्सल एक जैसे होते हैं।

एक घटक, तीन रूप: **रेज़िडेंट ट्रे** (डेस्कटॉप डिफ़ॉल्ट — ऑटोस्टार्ट, सेटिंग्स डायलॉग और पेजिंग, ज़ूम, मिलीमीटर रूलर व प्रिंटर/कागज़/अभिविन्यास स्विचिंग वाली नेटिव प्रिंट पूर्वावलोकन विंडो), **हेडलेस सर्वर** (`--install` इसे अनअटेंडेड डिप्लॉयमेंट के लिए systemd/launchd/Windows सेवाओं में पंजीकृत करता है) और **विज़ुअल डिज़ाइनर** (स्कैन की बैकग्राउंड इंपोर्ट व कैलिब्रेट, एलिमेंट खींचें, वेरिएबल बाइंड करें, सैंपल डेटा से पूर्वावलोकन, टेस्ट-प्रिंट)।

सुरक्षा और इंटीग्रेशन भी उतने ही संपूर्ण हैं: टोकन प्रमाणीकरण, HTTPS/WSS (सेल्फ़-साइन्ड या कस्टम प्रमाणपत्र), URL डेटा स्रोत, होस्टेड JS SDK (`wxprint.js`), Lodop-शैली स्क्रिप्ट API, 8 बैकएंड भाषाओं में उदाहरण और 23 श्रेणियों की फ़ीचर गैलरी; 21 इंटरफ़ेस भाषाएँ, डार्क व लाइट थीम और बिल्ट-इन अपडेट जाँच। ई-कॉमर्स वेबिल से लेकर वित्तीय विवरणी तक, एक डेस्कटॉप से लेकर LAN प्रिंट सर्वर तक — एक ही पैकेज सब करता है।

## डाउनलोड

- [दस्तावेज़](https://www.oupula.com/wiki/wxprint.html)
- [डाउनलोड](https://www.oupula.com/download/wxprint.html)
- [चेंजलॉग](https://github.com/oupula/wxprint/releases)
- [उत्पाद](https://www.oupula.com/products.html)

## ऑनलाइन इंस्टॉल (अनुशंसित) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- रनटाइम निर्भरता: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## मैन्युअल इंस्टॉलेशन

- **wxprint-designer** → `wxprint-designer_*` packages ([डाउनलोड](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (रनटाइम निर्भरता)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## विषय-सूची
| अध्याय | विषय |
|---|---|
| अध्याय 1 परिचय और त्वरित शुरुआत | घटक, फ़ीचर, आवश्यकताएँ, इंस्टॉलेशन, पहला प्रिंट |
| अध्याय 2 आर्किटेक्चर और डिप्लॉयमेंट रूप | तीन रूप, रेंडर पाइपलाइन, जॉब जीवनचक्र, आउटपुट परत |
| अध्याय 3 सर्वर, कॉन्फ़िगरेशन और सुरक्षा | हेडलेस सेवा, सिस्टम-सेवा पंजीकरण, config.json फ़ील्ड संदर्भ, प्रमाणीकरण और TLS |
| अध्याय 4 HTTP API संदर्भ | एंडपॉइंट-वार पैरामीटर तालिकाएँ, रिक्वेस्ट/रिस्पॉन्स उदाहरण, त्रुटि कोड |
| अध्याय 5 WebSocket प्रोटोकॉल और JS SDK | मैसेज/इवेंट फ़ील्ड तालिकाएँ, SDK मेथड संदर्भ, कोड सैंपल |
| अध्याय 6 स्क्रिप्ट API संदर्भ | वर्ब-दर-वर्ब पैरामीटर, पूरे curl/JS सैंपल |
| अध्याय 7 टेम्पलेट प्रारूप संदर्भ | एलिमेंट फ़ील्ड तालिकाएँ, वेरिएबल और फ़िल्टर, प्रिंटर कैलिब्रेशन, एक पूर्ण टेम्पलेट |
| अध्याय 8 प्रिंट डिज़ाइनर | कैनवास और एलिमेंट, प्रॉपर्टी पैनल, बैकग्राउंड कैलिब्रेशन, पूर्वावलोकन और टेस्ट प्रिंट |
| अध्याय 9 ट्रे और प्रिंट पूर्वावलोकन | ट्रे मेन्यू, सेटिंग्स डायलॉग, नेटिव पूर्वावलोकन विंडो |
| अध्याय 10 इंटीग्रेशन गाइड और कोड सैंपल | Python/Node/Java/Go/PHP/C#/Ruby का पूरा कोड, वेब इंटीग्रेशन |
| अध्याय 11 समस्या निवारण | अक्सर पूछे जाने वाले प्रश्न और ज्ञात सीमाएँ |

---

© 2009–2026 Oupula Tech · सर्वाधिकार सुरक्षित

[उत्पाद](https://www.oupula.com/products.html) · [सेवा की शर्तें](https://www.oupula.com/terms.html) · [गोपनीयता नीति](https://www.oupula.com/privacy.html)
