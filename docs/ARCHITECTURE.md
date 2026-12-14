# Kiến trúc

## Quyết định ban đầu

Dùng Flutter/Dart cho một giao diện thích ứng trên Android, DeX và desktop. Lõi Markdown phải độc lập với widget để kiểm thử và thay thư viện kết xuất khi cần.

Không khóa kiến trúc vào một thư viện Markdown cụ thể trước bản mẫu. Bản mẫu phải so sánh ít nhất hai lựa chọn theo: CommonMark/GFM, bảng, hình ảnh, chọn văn bản, hiệu năng file lớn, khả năng tùy biến, giấy phép và bảo trì.

## Lớp hệ thống

```text
lib/
  app/        khởi tạo, điều hướng, chủ đề, cài đặt
  core/       mô hình tài liệu, phân tích Markdown, tìm kiếm, mục lục
  features/   thư viện file, trình xem, trình sửa, cài đặt
  platform/   adapter file, cửa sổ, phím tắt, chia sẻ, in/xuất
```

- `core` không phụ thuộc giao diện hoặc hệ điều hành.
- `features` chỉ gọi dịch vụ qua giao diện trừu tượng.
- `platform` chứa khác biệt Android/DeX/Windows/Linux/macOS.
- Trạng thái tài liệu gồm nội dung gốc, nội dung đang sửa, đường dẫn/quyền truy cập, vị trí cuộn, lựa chọn và trạng thái chưa lưu.

## File và quyền truy cập

- Android dùng Storage Access Framework; lưu quyền URI bền vững khi người dùng cho phép.
- Desktop dùng đường dẫn file và theo dõi thay đổi bên ngoài có kiểm soát.
- Không yêu cầu quyền truy cập toàn bộ bộ nhớ nếu không thật cần.
- Lưu an toàn: ghi tạm, kiểm tra, thay thế nguyên tử khi nền tảng hỗ trợ; giữ bản khôi phục khi ghi lỗi.
- Phát hiện file bị sửa bên ngoài, không ghi đè im lặng.

## Kết xuất và bảo mật nội dung

- Markdown là dữ liệu không tin cậy.
- HTML nhúng phải được làm sạch hoặc tắt theo mặc định; không chạy JavaScript từ tài liệu.
- Liên kết ngoài mở qua xác nhận/hệ điều hành; chặn scheme nguy hiểm.
- Hình ảnh cục bộ chỉ đọc trong phạm vi người dùng cấp; giới hạn kích thước và số lượng.
- File rất lớn phải phân trang/ảo hóa hoặc cảnh báo, không treo giao diện.

## Giao diện thích ứng

- Hẹp: một cột, điều hướng dưới hoặc ngăn kéo.
- Trung bình: tài liệu + mục lục có thể đóng mở.
- Rộng/DeX/desktop: thư viện, tài liệu, mục lục; xem/sửa chia đôi.
- Mọi thao tác chính dùng được bằng cảm ứng, chuột và bàn phím.
- Không suy luận DeX chỉ từ kích thước; kiểm tra khả năng cửa sổ, chuột, bàn phím và thay đổi cấu hình.

## Kiểm thử

- Unit test cho parser adapter, mục lục, tìm kiếm, trạng thái lưu.
- Widget test cho bố cục hẹp/rộng và phím tắt.
- Integration test mở, sửa, lưu, khôi phục.
- Golden test có chọn lọc cho kết xuất cốt lõi.
- Fuzz/property test cho đầu vào Markdown bất thường và giới hạn tài nguyên.
