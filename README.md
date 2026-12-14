# Markdown View

[English](README.en.md) · [Lộ trình](ROADMAP.md) · [Kiến trúc](docs/ARCHITECTURE.md)

Markdown View là ứng dụng mã nguồn mở để xem và chỉnh sửa Markdown, phát triển nhỏ giọt theo thứ tự:

1. Android
2. Samsung DeX
3. Windows
4. Linux
5. macOS

Mục tiêu là một trải nghiệm đọc nhanh, sạch, dùng tốt với file cục bộ, không bắt buộc tài khoản và không gửi nội dung tài liệu lên máy chủ.

> Trạng thái: giai đoạn khởi tạo và lập kế hoạch. Chưa có bản dựng phát hành, chưa đăng Google Play.

## Tính năng dự kiến

- Mở file `.md`, `.markdown`, `.txt` từ bộ chọn file và liên kết mở file của hệ điều hành.
- Xem Markdown: tiêu đề, danh sách, bảng, trích dẫn, mã nguồn, liên kết, hình ảnh, task list, chú thích, công thức và sơ đồ ở các giai đoạn sau.
- Chỉnh sửa văn bản thuần, xem trước trực tiếp hoặc chia đôi màn hình khi đủ rộng.
- Tìm kiếm trong tài liệu, mục lục theo tiêu đề, chuyển nhanh tới mục.
- Gần đây, đánh dấu, thư mục yêu thích và khôi phục phiên làm việc.
- Chủ đề sáng/tối, cỡ chữ, độ rộng dòng, phông chữ đọc và phông đơn cách.
- Xuất HTML/PDF ở giai đoạn sau; in ấn trên desktop.
- Hoạt động ngoại tuyến; file thuộc về người dùng.

## Samsung DeX

DeX là một mốc riêng, không chỉ là Android phóng to:

- Bố cục cửa sổ lớn, thay đổi kích thước tự do, nhiều cột.
- Chuột: hover, cuộn, chọn văn bản, menu chuột phải.
- Bàn phím: phím tắt mở/lưu/tìm kiếm/chuyển chế độ xem-sửa, điều hướng mục lục.
- Kéo thả file, chia màn hình và trạng thái cửa sổ được khôi phục.
- Kiểm thử trên thiết bị Samsung thật và màn hình ngoài.

## Nguyên tắc phát triển nhỏ giọt

Mỗi giai đoạn chỉ mở rộng khi bản trước dùng được thật, có kiểm thử và bản phát hành thử nghiệm. Không làm đồng thời năm nền tảng. Android ổn định trước, tối ưu DeX tiếp theo, rồi mới đóng gói Windows, Linux và macOS.

## Công nghệ đề xuất

Flutter và Dart cho giao diện dùng chung; lớp lõi Markdown độc lập giao diện; adapter riêng cho file, phím tắt, cửa sổ và đóng gói từng hệ điều hành. Quyết định cuối cùng được ghi trong [kiến trúc](docs/ARCHITECTURE.md) sau bản mẫu Android đầu tiên.

## Đóng góp

Xem [CONTRIBUTING.md](CONTRIBUTING.md). Mọi đóng góp theo giấy phép MIT.

## Riêng tư và bảo mật

Ứng dụng dự kiến xử lý tài liệu ngay trên thiết bị, không thu thập nội dung file, không quảng cáo theo dõi. Xem [PRIVACY.md](PRIVACY.md) và [SECURITY.md](SECURITY.md).

## Giấy phép

[MIT](LICENSE).
