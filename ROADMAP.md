# Lộ trình Markdown View

Nguyên tắc: nhỏ giọt, dùng được thật ở từng mốc, không mở nền tảng mới khi mốc trước chưa ổn định.

## Giai đoạn 0 — Nền móng

- Chốt tên, nhận diện, giấy phép MIT, quy trình đóng góp.
- Bản mẫu Android mở một file Markdown và hiển thị nội dung cơ bản.
- Bộ file mẫu kiểm thử: tiếng Việt, bảng, mã nguồn, hình ảnh, liên kết, file lớn.
- CI kiểm tra tài liệu; sau khi có mã ứng dụng, thêm phân tích tĩnh và test.

Tiêu chí xong: mở được file mẫu trên Android thật, không mất dữ liệu, có bản APK thử nghiệm nội bộ.

## Giai đoạn 1 — Android MVP

- Bộ chọn file, mở bằng ứng dụng khác, gần đây.
- Xem Markdown đầy đủ phần cốt lõi, mục lục, tìm kiếm.
- Chỉnh sửa, lưu, lưu thành, cảnh báo thay đổi chưa lưu, tự khôi phục bản nháp.
- Chủ đề sáng/tối, cỡ chữ, TalkBack, xoay màn hình, màn hình gập/máy tính bảng cơ bản.
- Kiểm thử đơn vị, widget, tích hợp và file lớn/độc hại.
- Phát hành thử nghiệm GitHub; chuẩn bị Google Play closed testing.

Tiêu chí xong: dùng hằng ngày để đọc và sửa file cục bộ; không cần tài khoản; không gửi nội dung tài liệu ra mạng.

## Giai đoạn 2 — Samsung DeX

- Bố cục thích ứng theo chiều rộng cửa sổ, không khóa hướng.
- Nhiều cột: thư mục/gần đây, tài liệu, mục lục.
- Chuột phải, hover, cuộn, chọn văn bản, kéo thả file.
- Phím tắt đầy đủ và màn hình trợ giúp phím tắt.
- Chia đôi xem/sửa, chia màn hình hệ thống, khôi phục kích thước/vị trí.
- Kiểm thử thiết bị Samsung, DeX không dây/có dây, màn hình ngoài, bàn phím và chuột thật.

Tiêu chí xong: làm việc như ứng dụng desktop trong DeX mà không phá trải nghiệm điện thoại.

## Giai đoạn 3 — Windows

- Đóng gói MSIX hoặc installer ký số; bản portable nếu khả thi.
- Liên kết đuôi file, kéo thả, menu ngữ cảnh, phím tắt Windows.
- In, xuất HTML/PDF, cập nhật qua GitHub Releases trước khi xét Microsoft Store.
- Kiểm thử Windows 10/11, màn hình DPI cao, đường dẫn Unicode/tiếng Việt.

## Giai đoạn 4 — Linux

- Đóng gói AppImage và Flatpak trước; `.deb`/`.rpm` khi có người duy trì.
- Tích hợp desktop entry, MIME type, biểu tượng, Wayland/X11.
- Kiểm thử Ubuntu/Debian và Fedora; đường dẫn, quyền file, font hệ thống.

## Giai đoạn 5 — macOS

- Đóng gói `.app`/DMG, ký và notarize khi có tài khoản Apple Developer.
- Liên kết file, menu hệ thống, phím tắt Command, kéo thả, in/xuất.
- Kiểm thử Apple Silicon và Intel nếu còn hỗ trợ; Gatekeeper và quyền truy cập thư mục.

## Giai đoạn 6 — Mở rộng có kiểm soát

Chỉ xét sau khi năm nền tảng ổn định:

- Công thức toán, Mermaid/diagram, chú thích nâng cao.
- Nhiều tab/cửa sổ, không gian làm việc theo thư mục.
- Đồng bộ tùy chọn qua thư mục người dùng tự chọn; không tự dựng máy chủ.
- Plugin hoặc chủ đề cộng đồng nếu mô hình bảo mật rõ ràng.

## Nhịp phát hành

- Bản vá nhỏ khi sửa lỗi quan trọng.
- Bản thử nghiệm GitHub theo mốc tính năng.
- Android: internal testing → closed testing → production trên Google Play.
- Mỗi bản phát hành có ghi chú thay đổi, checksum, hướng dẫn cài đặt và vấn đề đã biết.
