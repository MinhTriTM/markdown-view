# Quy trình phát hành Google Play

Chưa đăng Google Play cho tới khi có bản dựng Android ổn định và tài khoản nhà phát triển hợp lệ.

## Điều kiện trước khi nộp

- Tên gói ứng dụng cố định, biểu tượng, ảnh chụp màn hình, mô tả tiếng Việt và tiếng Anh.
- Chính sách riêng tư công khai tại URL ổn định, khớp hành vi thật của bản dựng.
- Khai báo Data safety, quyền truy cập, đối tượng người dùng, nội dung và quảng cáo chính xác.
- Android App Bundle (`.aab`) ký bằng khóa phát hành; khóa và mật khẩu không nằm trong repo.
- Target API theo yêu cầu hiện hành của Google Play tại thời điểm nộp.
- Kiểm thử cài mới, nâng cấp, gỡ cài đặt, quyền file, xoay màn hình, DeX và thiết bị cấu hình thấp.

## Các vòng thử nghiệm

1. Internal testing: nhóm nhỏ, kiểm tra cài đặt và lỗi nghiêm trọng.
2. Closed testing: người dùng thật, thu thập phản hồi, sửa lỗi mất dữ liệu và kết xuất.
3. Production theo đợt nhỏ, theo dõi crash/ANR và đánh giá trước khi mở rộng.

## Mỗi bản phát hành

- Tăng versionName/versionCode có quy tắc.
- Ghi chú phát hành tiếng Việt và tiếng Anh.
- Lưu checksum, commit tương ứng và ghi chú kiểm thử.
- Không đưa khóa ký, token, file cấu hình bí mật vào GitHub.
- Có kế hoạch rollback/hotfix; không hứa tính năng chưa có trong bản dựng.
