# Gọi Gia Đình 0.5.0 (Android)

APK chính thức versionName `0.5.0`, versionCode `5`, Android 7.0 trở lên. Khuyến nghị dùng với add-on Family VoIP `0.5.0` (vẫn dùng được với `0.4.0`/`0.3.0`).

## Tải về

- `family_voip-android-0.5.0-release.apk`
- `SHA256SUMS`

SHA-256 APK:

```text
df1345dab5e17abede200d5c3d9fc4473849a2bacf994fed1006ff899db9aee1  family_voip-android-0.5.0-release.apk
```

## Có gì mới

- **Sửa lỗi Android 12–16 cắt micro khi chạy nền/khoá màn hình:** foreground service khai báo type `specialUse|microphone|camera`; khi cuộc gọi bắt đầu lúc app đang mở, service nâng type để hệ thống không tắt micro (và camera nếu gọi video), kết thúc cuộc gọi hạ về `specialUse`. Cuộc gọi vẫn giữ micro khi công tắc **Trực tuyến nền** đang tắt.
- **Chống chặn chạy nền trên Android 12–16/ROM hãng:** bọc an toàn lỗi khởi động foreground service; nếu Android 15/16 hoặc ROM chặn tự bật lại sau reboot, app đăng thông báo **“Trực tuyến nền chưa tự bật lại”** để mở app.
- **Bảng Chạy nền & quyền micro trong Cài đặt:** xem trạng thái Micro, Camera, Tối ưu pin, Chạy nền bị hạn chế, Thông báo, Toàn màn hình; bấm sửa nhanh, xin miễn tối ưu pin trực tiếp và mở màn tự khởi chạy theo ROM (Xiaomi, Huawei/Honor, OPPO/Realme/OnePlus, vivo/iQOO, Asus, Meizu).
- **WebView an toàn hơn:** chỉ cấp quyền micro/camera cho đúng origin máy chủ add-on; xử lý edge-to-edge/insets cho Android 15/16.
- **Giao diện tối ưu theo thiết bị:** sidebar thu thành dải icon trên màn 961–1260px; thẻ gọi gọn 2 cột trên điện thoại; chat full màn hình (ẩn topbar/bottom nav) khi mở hội thoại trên điện thoại; Cài đặt chia cột cân bằng trên màn rộng; modal dạng tấm trượt từ đáy; thanh nút cuộc gọi không rớt hàng ở màn 320px và gọn trên màn thấp/xoay ngang.

## Nâng cấp

- Từ APK 0.4.0: cài đè trực tiếp, giữ dữ liệu app và phiên đăng nhập (cùng upload key).
- Từ APK 0.2.0 (debug key cũ): gỡ bản 0.2.0 một lần rồi cài 0.5.0; dữ liệu trên add-on giữ nguyên.
- Add-on live nên cập nhật lên `0.5.0` để có bảng **Chạy nền & quyền micro** và giao diện mới.

## Kiểm thử

- Build APK/AAB ký upload key thành công; AAB `0.5.0` hợp lệ bằng bundletool; manifest có `specialUse|microphone|camera`, quyền mới và `BootReceiver`.
- Backend add-on 0.5.0 pass 34 pytest, ruff; giao diện web được kiểm tra bằng trình duyệt headless ở 320–1920px và landscape 844×390.
- **Chưa chạy trên thiết bị Android thật trong lab:** cần kiểm tra thủ công micro khi khoá màn hình, reboot trên Android 15/16, màn tự khởi chạy ROM hãng, nút Gọi lại, Bluetooth và hao pin trước khi phát hành diện rộng.
