# WxPrint โดยสังเขป

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint เป็นบริการพิมพ์เว็บข้ามแพลตฟอร์มที่พัฒนาด้วย Rust ทั้งหมด ใช้งานได้บน Windows, macOS และ Linux หน้าเว็บส่งงานผ่าน WebSocket และภาษาแบ็กเอนด์ (Java, Python, Go, PHP, Node.js, C#…) ผ่าน HTTP บริการจะเรนเดอร์ฝั่งเซิร์ฟเวอร์และขับเครื่องพิมพ์ในเครื่องโดยตรง — ไม่ต้องพึ่งกล่องโต้ตอบการพิมพ์ของเบราว์เซอร์ ไม่ต้องติดตั้งปลั๊กอิน และไม่ต้องมีรันไทม์ภายนอก

เทมเพลตสองชนิดครอบคลุมทุกสถานการณ์การพิมพ์: **เทมเพลต overlay** วางข้อความ บาร์โค้ด คิวอาร์โค้ด ตาราง รูปภาพ และแผนภูมิที่พิกัดมิลลิเมตรจริงลงบนแบบฟอร์มที่พิมพ์ไว้ล่วงหน้า (แม่นยำ 0.01mm พิมพ์แบบแบตช์ต่อเนื่อง สำเนาสามชั้น ความสูงกระดาษต่อเนื่องแบบกำหนดเอง) ส่วน**เทมเพลต HTML** รับ HTML+CSS เต็มรูปแบบพร้อมไวยากรณ์ Twig ฉีดข้อมูลฝั่งเซิร์ฟเวอร์ และแบ่งหน้าอัตโนมัติสำหรับรายงานและเอกสาร เส้นทางทั้งสองให้ผลลัพธ์เป็น PDF เวกเตอร์ และการดูตัวอย่าง การพิมพ์ และการส่งออกเหมือนกันเป็นพิกเซลต่อพิกเซล

คอมโพเนนต์เดียวมาสามรูปแบบ: **ถาดระบบถาวร** (ค่าเริ่มต้นของเดสก์ท็อป — เปิดอัตโนมัติ กล่องโต้ตอบการตั้งค่า และหน้าต่างตัวอย่างงานพิมพ์แบบเนทีฟพร้อมเปลี่ยนหน้า ซูม ไม้บรรทัดมิลลิเมตร และการสลับเครื่องพิมพ์/กระดาษ/แนววาง) **เซิร์ฟเวอร์ headless** (`--install` ลงทะเบียนกับ systemd/launchd/บริการ Windows เพื่อใช้งานแบบไม่ต้องมีผู้ดูแล) และ**โปรแกรมออกแบบแบบภาพ** (นำเข้าและสอบเทียบภาพสแกนพื้นหลัง ลากองค์ประกอบ ผูกตัวแปร ดูตัวอย่างด้วยข้อมูลตัวอย่าง ทดสอบพิมพ์)

ความปลอดภัยและการเชื่อมต่อก็ครบไม่แพ้กัน: การยืนยันตัวตนด้วย token, HTTPS/WSS (ใบรับรอง self-signed หรือกำหนดเอง), แหล่งข้อมูล URL, JS SDK แบบโฮสต์ (`wxprint.js`), สคริปต์ API สไตล์ Lodop, ตัวอย่างใน 8 ภาษาแบ็กเอนด์ และแกลเลอรีความสามารถ 23 หมวด ภาษาอินเทอร์เฟซ 21 ภาษา ธีมมืดและสว่าง และการตรวจสอบการอัปเดตในตัว จากใบนำส่งอีคอมเมิร์ซถึงเอกสารสรุปยอดการเงิน จากเดสก์ท็อปเครื่องเดียวถึงเซิร์ฟเวอร์พิมพ์ใน LAN แพ็กเกจเดียวทำได้ทั้งหมด

## ดาวน์โหลด

- [เอกสาร](https://www.oupula.com/wiki/wxprint.html)
- [ดาวน์โหลด](https://www.oupula.com/download/wxprint.html)
- [บันทึกการเปลี่ยนแปลง](https://github.com/oupula/wxprint/releases)
- [ผลิตภัณฑ์](https://www.oupula.com/products.html)

## ติดตั้งออนไลน์ (แนะนำ) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- ไลบรารีที่จำเป็น: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## คู่มือการติดตั้งด้วยตนเอง

- **wxprint-designer** → `wxprint-designer_*` packages ([ดาวน์โหลด](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (ไลบรารีที่จำเป็น)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## สารบัญ
| บท | หัวข้อ |
|---|---|
| บทที่ 1 บทนำและเริ่มต้นใช้งานอย่างรวดเร็ว | คอมโพเนนต์ ความสามารถ ความต้องการของระบบ การติดตั้ง การพิมพ์ครั้งแรก |
| บทที่ 2 สถาปัตยกรรมและรูปแบบการปรับใช้ | รูปแบบทั้งสาม เส้นทางเรนเดอร์ วงจรชีวิตงานพิมพ์ เลเยอร์ผลลัพธ์ |
| บทที่ 3 เซิร์ฟเวอร์ การตั้งค่าและความปลอดภัย | บริการ headless การลงทะเบียนบริการระบบ เอกสารอ้างอิงฟิลด์ config.json การยืนยันตัวตนและ TLS |
| บทที่ 4 เอกสารอ้างอิง HTTP API | ตารางพารามิเตอร์รายเอนด์พอยต์ ตัวอย่างคำขอ/คำตอบ รหัสข้อผิดพลาด |
| บทที่ 5 โปรโตคอล WebSocket และ JS SDK | ตารางฟิลด์ข้อความ/เหตุการณ์ เอกสารอ้างอิงเมธอด SDK ตัวอย่างโค้ด |
| บทที่ 6 เอกสารอ้างอิงสคริปต์ API | พารามิเตอร์ราย verb ตัวอย่าง curl/JS ฉบับสมบูรณ์ |
| บทที่ 7 เอกสารอ้างอิงรูปแบบเทมเพลต | ตารางฟิลด์องค์ประกอบ ตัวแปรและฟิลเตอร์ การสอบเทียบเครื่องพิมพ์ เทมเพลตฉบับสมบูรณ์ |
| บทที่ 8 โปรแกรมออกแบบงานพิมพ์ | ผืนผ้าใบและองค์ประกอบ แผงคุณสมบัติ การสอบเทียบพื้นหลัง การดูตัวอย่างและทดสอบพิมพ์ |
| บทที่ 9 ถาดระบบและการดูตัวอย่างงานพิมพ์ | เมนูถาดระบบ กล่องโต้ตอบการตั้งค่า หน้าต่างตัวอย่างแบบเนทีฟ |
| บทที่ 10 คู่มือการเชื่อมต่อและตัวอย่างโค้ด | โค้ดฉบับสมบูรณ์สำหรับ Python/Node/Java/Go/PHP/C#/Ruby การเชื่อมต่อหน้าเว็บ |
| บทที่ 11 การแก้ปัญหา | คำถามที่พบบ่อยและข้อจำกัดที่ทราบ |

---

© 2009–2026 Oupula Tech · สงวนลิขสิทธิ์ทั้งหมด

[ผลิตภัณฑ์](https://www.oupula.com/products.html) · [เงื่อนไขการให้บริการ](https://www.oupula.com/terms.html) · [นโยบายความเป็นส่วนตัว](https://www.oupula.com/privacy.html)
