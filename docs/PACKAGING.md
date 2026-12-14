# Đóng gói theo nền tảng

| Thứ tự | Nền tảng | Định dạng dự kiến | Kênh đầu tiên |
|---:|---|---|---|
| 1 | Android | AAB cho Play, APK thử nghiệm | GitHub Releases, Google Play testing |
| 2 | Samsung DeX | Cùng gói Android, tối ưu cửa sổ/phím/chuột | Google Play |
| 3 | Windows | MSIX/installer, portable nếu khả thi | GitHub Releases |
| 4 | Linux | AppImage, Flatpak; deb/rpm sau | GitHub Releases |
| 5 | macOS | DMG chứa `.app`, ký/notarize khi có tài khoản | GitHub Releases |

Mỗi gói phát hành phải có phiên bản, checksum SHA-256, ghi chú thay đổi, yêu cầu hệ thống và vấn đề đã biết. Khóa ký và thông tin xác thực chỉ nằm trong kho bí mật của CI hoặc máy phát hành, không nằm trong mã nguồn.
