# Kiểm thử

## Ma trận tối thiểu

- Android điện thoại cấu hình thấp/trung, máy tính bảng hoặc màn hình gập.
- Samsung DeX với màn hình ngoài, chuột, bàn phím, thay đổi kích thước liên tục.
- Windows 10/11, Linux Wayland/X11, macOS Apple Silicon khi tới giai đoạn tương ứng.
- Tiếng Việt có dấu, Unicode tổ hợp, emoji, RTL nếu thư viện hỗ trợ.
- File rỗng, file rất lớn, dòng cực dài, bảng rộng, hình ảnh thiếu, liên kết hỏng, HTML độc hại.
- Mất quyền file, file bị xóa/di chuyển/sửa bên ngoài, đĩa đầy, ứng dụng bị hệ điều hành đóng.

## Cổng chất lượng

- Phân tích tĩnh sạch hoặc ngoại lệ được ghi rõ.
- Unit/widget/integration test liên quan đạt.
- Không mất nội dung khi sửa, lưu, xoay màn hình, đổi kích thước DeX hoặc khôi phục phiên.
- Kiểm tra khả năng tiếp cận: nhãn, thứ tự tiêu điểm, độ tương phản, cỡ chữ lớn.
- Đo thời gian mở file mẫu và bộ nhớ; ghi số liệu thật, không ước lượng thành kết quả.
