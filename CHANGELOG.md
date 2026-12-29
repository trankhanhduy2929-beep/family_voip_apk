# Lịch sử phiên bản APK Gọi Gia Đình

## 0.5.3 - 28/12/2026

- **Chế độ demo cho Google Play review:** nút **Dùng thử bản demo (không cần máy chủ)** ở màn hình đầu mở giao diện Gọi Gia Đình thật với dữ liệu mẫu cục bộ. Không gọi mạng, không dùng micro/camera thật, không bật service nền, không cần tài khoản hay quyền Android.
- Mock REST/WebSocket/native/WebRTC ngay trong WebView: chat có trả lời tự động, gọi thoại/video mô phỏng (video canvas, lọc ồn, đường âm thanh, thông số), cuộc gọi đến thử, thêm/sửa thành viên, tạo nhóm, gửi ảnh, đổi PIN, đăng xuất/chọn hồ sơ khác. Thanh **DEMO** ghi rõ dữ liệu mẫu, có **Gọi đến thử** và **Thoát demo**.
- `versionCode` 8, `versionName` 0.5.3; ký cùng upload key, cài đè 0.4.0/0.5.0/0.5.1/0.5.2; SDK Android giữ 0.5.1; add-on bump 0.5.3 (không đổi máy chủ).
- Thêm [PLAY_STORE.md](PLAY_STORE.md) với hướng dẫn App access, khai báo foreground service/quyền và checklist trước khi upload.

## 0.5.2 - 26/12/2026

- **Sửa màn hình đen sau khi đăng nhập trên tablet Android 16:** bỏ toàn bộ hiệu ứng blur `backdrop-filter` khỏi giao diện (sidebar, thanh điều hướng dưới, modal, nút gọi, thông số kết nối); các bề mặt kính chuyển sang nền gần đặc 0.96, giữ nguyên bảng màu ấm/xanh thông/gạch nung và light/dark.
- **SDK Android 0.5.1:** bỏ ép `WebView.setLayerType(LAYER_TYPE_HARDWARE)`, dùng layer mặc định (`LAYER_TYPE_NONE`) để WebView không bị mất layer/đen sau hộp thoại quyền thông báo hoặc khi resume trên tablet.
- Bỏ `fitsSystemWindows` trùng với xử lý insets edge-to-edge; app `versionCode` 7, `versionName` 0.5.2, ký cùng upload key, cài đè trực tiếp lên 0.4.0/0.5.0/0.5.1; không đổi dữ liệu hay giao thức.
- Dùng tốt nhất với add-on Family VoIP 0.5.2.

## 0.5.1 - 26/12/2026

- **Kết nối nhanh bằng tên miền:** nhận liên kết `familyvoip://connect?url=...` từ nút **Mở nhanh trong app** trên web Cài đặt add-on (0.5.1) để tự điền máy chủ và kết nối ngay.
- Thêm nút **Dán địa chỉ đã sao chép** ở màn hình máy chủ: tự tách URL HTTPS từ bộ nhớ tạm, chuẩn hoá và kết nối.
- Tài liệu hướng dẫn tạo subdomain trỏ add-on HTTPS 8443 và cấu hình `public_url` cho 4G/ngoài LAN.
- `versionCode` 6, `versionName` 0.5.1; ký cùng upload key, cài đè trực tiếp 0.4.0/0.5.0; vẫn dùng SDK 0.5.0.

## 0.5.0 - 25/12/2026

- Sửa lỗi Android 12–16 cắt micro khi khoá màn hình/chuyển app: foreground service type `specialUse|microphone|camera`, tự nâng khi bắt đầu gọi và hạ khi kết thúc; giữ micro kể cả khi tắt **Trực tuyến nền**.
- Chống chặn chạy nền: bọc an toàn `ForegroundServiceStartNotAllowedException`/`SecurityException`; `BootReceiver` nhắc mở app nếu Android 15/16 hoặc ROM hãng chặn tự bật lại.
- Thêm bảng **Chạy nền & quyền micro** trong Cài đặt: trạng thái micro, camera, tối ưu pin, hạn chế chạy nền, thông báo, toàn màn hình; nút sửa nhanh, xin miễn tối ưu pin trực tiếp và mở màn tự khởi chạy ROM hãng.
- WebView chỉ cấp quyền micro/camera cho đúng origin máy chủ add-on; xử lý edge-to-edge/insets trên Android 15/16.
- Giao diện tối ưu theo thiết bị: sidebar dải icon trên màn 961–1260px, thẻ gọi gọn 2 cột, chat full màn hình trên điện thoại, Cài đặt chia cột cân bằng trên màn rộng, modal tấm trượt từ đáy, nút cuộc gọi không rớt hàng ở 320px và gọn trên màn thấp/xoay ngang.
- Tương thích add-on Family VoIP 0.5.0 (vẫn dùng được với 0.4.0/0.3.0 nhưng thiếu bảng chẩn đoán mới). `versionCode` 5, ký cùng upload key 0.4.0, cài đè trực tiếp; người cài APK 0.2.0 vẫn cần gỡ một lần.

## 0.4.0 - 25/12/2026

- Thêm thông báo **tin nhắn mới** (kèm tên người gửi/tên nhóm; bấm mở đúng hội thoại) và **cuộc gọi nhỡ** (kèm nút **Gọi lại**) khi app đóng hoặc chạy nền.
- Thêm `BootReceiver` tự bật lại trực tuyến nền sau khi khởi động lại máy hoặc cập nhật app (Android 15/ROM hãng có thể chặn).
- Thêm nút **Âm thanh** trong cuộc gọi: loa ngoài, ống nghe, tai nghe có dây, Bluetooth; tự xin quyền `BLUETOOTH_CONNECT` khi cần.
- Thêm công tắc **Trực tuyến nền** trong Cài đặt để tắt service nền khi muốn tiết kiệm pin; service nhả wake lock/Wi-Fi lock khi app đang mở.
- Thêm nút **Kiểm tra bản cập nhật** mở GitHub Releases của repo APK.
- Token trực tuyến nền được mã hoá AES-GCM bằng khoá trong Android Keystore; tự mã hoá lại token cũ.
- Thêm mục **Thiết bị đang đăng nhập** trong Cài đặt: xem thiết bị và thu hồi phiên từ xa (quản trị thấy toàn bộ gia đình).
- App chuyển sang module SDK `familyvoip-client` phiên bản 0.4.0; `versionCode` 4, `versionName` 0.4.0.
- **Đổi khoá ký:** bản 0.4.0 ký bằng upload key phát hành mới thay cho debug key của 0.2.0. Người dùng phải gỡ APK 0.2.0 một lần rồi cài lại; dữ liệu trên add-on giữ nguyên.
- Tương thích add-on Family VoIP 0.4.0; với add-on 0.3.0 vẫn nhận được thông báo nhưng tên nhóm có thể dùng giá trị dự phòng.

## 0.2.0 - 25/12/2026

- Thêm foreground service **Gọi Gia Đình đang trực tuyến**: giữ WebSocket nền, wake lock và Wi-Fi lock để nhận cuộc gọi khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm.
- Thêm WebSocket client RFC 6455 không phụ thuộc thư viện ngoài, tự kết nối lại khi mạng chập chờn và tự xoá token khi phiên hết hạn.
- Thông báo cuộc gọi đến ưu tiên cao, chuông và rung native; hỗ trợ full-screen intent trên màn hình khoá khi hệ thống cho phép.
- Nút thao tác trên thông báo: **Nghe máy**, **Trả lời video**, **Chỉ nghe**, **Từ chối**. Bấm trả lời mở app, khôi phục lời mời gọi và kết nối WebRTC; bấm từ chối xử lý ngay trên service.
- Thêm trạng thái chạy nền và các nút **Quyền thông báo**, **Toàn màn hình**, **Tối ưu pin** trong Cài đặt → Gọi trên điện thoại.
- Kết thúc cuộc gọi qua WebSocket nền nếu WebView bị đóng giữa cuộc gọi; giữ chuông nếu chỉ đang đổ chuông để có thể trả lời từ thông báo.
- Tương thích add-on Family VoIP 0.2.0 và 0.3.0. Dùng cùng khoá ký với 0.1.0 để cài đè giữ dữ liệu.

## 0.1.0

- Bản đầu tiên của app Android WebView native cho Family VoIP.
- Tự dò máy chủ trong LAN qua UDP 8096 hoặc nhập địa chỉ HTTPS.
- Gọi thoại/video WebRTC, nhận và trả lời cuộc gọi, chat gia đình, chat riêng, nhóm tự tạo, quản lý người thân và PIN.
- Chống ồn, tự tối ưu băng thông, xem thông số cuộc gọi P2P/TURN.
- Giữ màn hình sáng khi gọi, chọn ảnh từ trình chọn tệp, giới hạn chấp nhận chứng chỉ tự ký cho đúng máy chủ đã cấu hình.
