# Bảo mật

## Báo cáo lỗ hổng

Không đăng chi tiết khai thác trong issue công khai. Hãy dùng kênh báo cáo bảo mật riêng của GitHub khi repo bật tính năng đó, hoặc liên hệ người duy trì qua thông tin công khai trên hồ sơ GitHub.

## Nguyên tắc

- Coi mọi file Markdown, HTML nhúng, hình ảnh và liên kết là đầu vào không tin cậy.
- Không chạy script từ tài liệu.
- Làm sạch HTML hoặc kết xuất an toàn; chặn scheme liên kết nguy hiểm.
- Giới hạn kích thước file, hình ảnh, độ sâu cấu trúc và thời gian phân tích.
- Xin quyền file tối thiểu; không ghi đè file khi chưa xác nhận xung đột.
- Không commit khóa ký, token, mật khẩu, file `.env` thật hoặc dữ liệu người dùng.
- Cập nhật phụ thuộc và kiểm tra giấy phép trước phát hành.
