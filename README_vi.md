# WxPrint trong một cái nhìn

[![Latest version](https://api.oupula.com/product/wxprint/release?style=titanium&size=tiny)](https://github.com/oupula/wxprint/releases)

[English](README.md) · [العربية](README_ar.md) · [Deutsch](README_de.md) · [Español](README_es.md) · [Français](README_fr.md) · [हिन्दी](README_hi.md) · [Bahasa Indonesia](README_id.md) · [Italiano](README_it.md) · [日本語](README_ja.md) · [한국어](README_ko.md) · [Nederlands](README_nl.md) · [Polski](README_pl.md) · [Português](README_pt.md) · [Русский](README_ru.md) · [Svenska](README_sv.md) · [ไทย](README_th.md) · [Türkçe](README_tr.md) · [Tiếng Việt](README_vi.md) · [简体中文](README_zh-CN.md) · [繁體中文（香港）](README_zh-HK.md) · [繁體中文（台灣）](README_zh-TW.md)

WxPrint là dịch vụ in web đa nền tảng được viết hoàn toàn bằng Rust, chạy trên Windows, macOS và Linux. Trang web gửi yêu cầu qua WebSocket, các ngôn ngữ backend (Java, Python, Go, PHP, Node.js, C#…) qua HTTP; dịch vụ kết xuất phía máy chủ và điều khiển trực tiếp máy in cục bộ — không hộp thoại in của trình duyệt, không plugin, không runtime bên ngoài.

Hai loại mẫu phủ mọi kịch bản in: **mẫu overlay** đặt văn bản, mã vạch, mã QR, bảng, hình ảnh và biểu đồ tại tọa độ milimét vật lý lên biểu mẫu in sẵn (độ chính xác 0,01mm, xuất lô liên tục, bản in ba liên, chiều cao giấy liên tục tùy chỉnh), còn **mẫu HTML** nhận HTML+CSS đầy đủ với cú pháp Twig, chèn dữ liệu phía máy chủ và tự phân trang cho báo cáo và tài liệu. Cả hai pipeline đều xuất PDF vector, và xem trước, in, xuất đều giống hệt nhau từng pixel.

Một thành phần, ba hình thái: **khay thường trú** (mặc định desktop — tự khởi động, hộp thoại cài đặt và cửa sổ xem trước bản in gốc với chuyển trang, thu phóng, thước milimét và chuyển máy in/khổ giấy/hướng giấy), **máy chủ không giao diện** (`--install` đăng ký nó với systemd/launchd/dịch vụ Windows để triển khai tự động), và **trình thiết kế trực quan** (nhập và hiệu chuẩn nền bản quét, kéo thả phần tử, ràng buộc biến, xem trước với dữ liệu mẫu, in thử).

Bảo mật và tích hợp cũng đầy đủ không kém: xác thực token, HTTPS/WSS (chứng chỉ tự ký hoặc tùy chỉnh), nguồn dữ liệu URL, JS SDK do máy chủ phân phát (`wxprint.js`), API script phong cách Lodop, ví dụ bằng 8 ngôn ngữ backend và bộ sưu tập tính năng 23 nhóm; 21 ngôn ngữ giao diện, chủ đề tối và sáng, kiểm tra bản cập nhật dựng sẵn. Từ vận đơn thương mại điện tử tới sao kê tài chính, từ một máy desktop đơn lẻ tới máy chủ in LAN, một gói duy nhất làm được tất cả.

## Tải xuống

- [Tài liệu](https://www.oupula.com/wiki/wxprint.html)
- [Tải xuống](https://www.oupula.com/download/wxprint.html)
- [Nhật ký thay đổi](https://github.com/oupula/wxprint/releases)
- [Sản phẩm](https://www.oupula.com/products.html)

## Cài đặt trực tuyến (khuyến nghị) — Linux / FreeBSD

```bash
curl -fsSL https://www.oupula.com/install.sh | sudo bash -s -- install wxprint wxprint-designer
```

- Thành phần phụ thuộc: `wxrt-common` (>= 1.0.12) — Linux / FreeBSD (included on this release page)
- Windows / macOS: libwxrt is bundled inside the package

## Hướng dẫn cài đặt thủ công

- **wxprint-designer** → `wxprint-designer_*` packages ([Tải xuống](https://github.com/oupula/wxprint/releases))
- **wxrt-common** → `wxrt-common_*` packages (Thành phần phụ thuộc)
- `*.deb` — `sudo apt install ./wxprint*.deb`
- `*.rpm` — `sudo dnf install ./wxprint*.rpm`
- `*.apk` — `sudo apk add --allow-untrusted ./wxprint*.apk`
- `*.tar.zst` (Arch/Manjaro) — `sudo pacman -U ./wxprint*.tar.zst`
- `*.appimage` — `chmod +x` then run the file
- FreeBSD `*.pkg` — `sudo pkg add ./wxprint*.pkg`
- macOS `*.dmg` / `*.pkg`, Windows `*.exe` / `*.msi` / `*.msix`, portable `*.tar.gz`


## Mục lục
| Chương | Chủ đề |
|---|---|
| Chương 1 Giới thiệu & Khởi động nhanh | Thành phần, tính năng, yêu cầu, cài đặt, bản in đầu tiên |
| Chương 2 Kiến trúc & Hình thái triển khai | Ba hình thái, pipeline kết xuất, vòng đời tác vụ, tầng đầu ra |
| Chương 3 Máy chủ, Cấu hình & Bảo mật | Dịch vụ không giao diện, đăng ký dịch vụ hệ thống, tham chiếu trường config.json, xác thực & TLS |
| Chương 4 Tài liệu tham khảo HTTP API | Bảng tham số từng điểm cuối, ví dụ yêu cầu/phản hồi, mã lỗi |
| Chương 5 Giao thức WebSocket & JS SDK | Bảng trường tin nhắn/sự kiện, tham chiếu phương thức SDK, mẫu mã |
| Chương 6 Tài liệu tham khảo Script API | Tham số từng động từ, mẫu curl/JS hoàn chỉnh |
| Chương 7 Tài liệu tham khảo Định dạng mẫu | Bảng trường phần tử, biến & bộ lọc, hiệu chuẩn máy in, một mẫu hoàn chỉnh |
| Chương 8 Trình thiết kế bản in | Canvas & phần tử, khung thuộc tính, hiệu chuẩn nền, xem trước & in thử |
| Chương 9 Khay & Xem trước bản in | Menu khay, hộp thoại cài đặt, cửa sổ xem trước gốc |
| Chương 10 Hướng dẫn tích hợp & Mẫu mã | Mã hoàn chỉnh cho Python/Node/Java/Go/PHP/C#/Ruby, tích hợp web |
| Chương 11 Xử lý sự cố | Hỏi đáp và các vấn đề đã biết |

---

© 2009–2026 Oupula Tech · Bảo lưu mọi quyền

[Sản phẩm](https://www.oupula.com/products.html) · [Điều khoản dịch vụ](https://www.oupula.com/terms.html) · [Chính sách bảo mật](https://www.oupula.com/privacy.html)
