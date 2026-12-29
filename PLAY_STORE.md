# Google Play — Gọi Gia Đình (Family VoIP)

Tài liệu chuẩn bị hồ sơ Play Console cho ứng dụng Android `vn.vndns.familyvoip`. Bản hiện tại: **0.5.3** (`versionCode 8`), AAB `dist/family_voip-0.5.3-release.aab`, APK `dist/family_voip-android-0.5.3-release.apk`.

## 1. App access (dán vào Play Console → App content → App access)

### English

> This app is the Android client for Family VoIP, a self-hosted family intercom that each family runs on its own Home Assistant add-on. Production use requires a server that the user hosts, so no shared production account exists.
>
> Reviewers can test the full app without a server or credentials:
> 1. Open the app.
> 2. On the first screen, tap **"Dùng thử bản demo (không cần máy chủ)"** (Try the demo, no server required).
> 3. The app opens the real interface with local sample data: 5 family members, group and direct chats, call history, simulated audio and video calls, profile settings and device settings. A **DEMO** bar stays at the top; **"Gọi đến thử"** simulates an incoming call and **"Thoát demo"** returns to the server setup screen.
>
> Everything in demo mode runs locally inside the app. It sends no network requests, uses no real microphone or camera, starts no foreground service, and requires no permissions. No login, server address, PIN, or demo account is needed.

### Tiếng Việt

> Đây là app Android của Family VoIP, tổng đài gia đình tự host trên add-on Home Assistant của từng nhà. Bản thật cần máy chủ do người dùng tự dựng nên không có tài khoản dùng chung.
>
> Người đánh giá có thể thử toàn bộ giao diện mà không cần máy chủ hay tài khoản:
> 1. Mở app.
> 2. Ở màn hình đầu, bấm **"Dùng thử bản demo (không cần máy chủ)"**.
> 3. App mở giao diện thật với dữ liệu mẫu cục bộ: 5 thành viên, chat nhóm và chat riêng, lịch sử cuộc gọi, gọi thoại/video mô phỏng, hồ sơ và cài đặt. Thanh **DEMO** luôn ở đầu màn hình; **"Gọi đến thử"** mô phỏng cuộc gọi đến, **"Thoát demo"** quay lại màn hình nhập máy chủ.
>
> Chế độ demo chạy hoàn toàn trên máy: không gọi mạng, không dùng micro/camera thật, không bật foreground service, không xin quyền. Không cần đăng nhập, địa chỉ máy chủ hay PIN.

## 2. Chế độ demo hoạt động thế nào

- Nút **Dùng thử bản demo (không cần máy chủ)** nằm ở màn hình nhập máy chủ (lần đầu mở app, hoặc **Cài đặt → Gọi trên điện thoại → Đổi máy chủ**).
- `MainActivity` gỡ SDK và nạp bộ giao diện đóng gói trong APK tại origin riêng `https://demo.familyvoip.local/` (request được `DemoWebViewClient` trả từ `assets/demo/`, không đi ra mạng). JavaScript giả lập REST API, WebSocket, native bridge và WebRTC trong `android/demo-assets/demo-mock.js`.
- Dữ liệu mẫu nằm trong bộ nhớ trang, gồm:
  - Gia đình Demo: Bạn, Mẹ, Ông Nội, Anh Minh, Bé Na (Bé Na đang vắng nhà).
  - Nhóm Nấu Ăn, chat riêng với từng người, tin nhắn mẫu, 3 cuộc gọi gần đây (trả lời, gọi nhỡ, video).
  - Tin nhắn gửi đi được lưu trong phiên demo và có trả lời tự động. Có thể thêm/sửa thành viên, đổi tên gia đình, tạo/sửa/xoá nhóm, gửi ảnh, đổi PIN, đổi hồ sơ, đăng xuất rồi chọn hồ sơ khác.
  - Gọi thoại/video: màn hình gọi, đồng hồ, tắt micro/camera, đổi lọc ồn, đổi đường âm thanh, bảng thông số và video mẫu vẽ bằng canvas. Không mở micro/camera thật.
  - Nút **Gọi đến thử** trên thanh DEMO mô phỏng cuộc gọi video/audio đến; có thể trả lời, trả lời video, chỉ nghe hoặc từ chối.
- Thoát demo: bấm **Thoát demo** hoặc nút Back khi đang ở trang Gọi nhanh. App gắn lại SDK và trở về màn hình nhập máy chủ; không đụng dữ liệu máy chủ thật (localStorage của bản demo nằm ở origin riêng).

Giới hạn của bản demo: không kết nối tới Home Assistant thật, không nhận thông báo nền thật, không gọi điện thật. Người đánh giá muốn thử bản thật cần cài add-on Family VoIP trên Home Assistant của mình.

## 3. Khai báo quyền và Foreground Service

Các quyền trong manifest (SDK `familyvoip-client` gộp cùng app):

| Quyền / thành phần | Mục đích | Ghi chú khai báo Play |
| --- | --- | --- |
| `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE` | Kết nối HTTPS/WSS tới máy chủ add-on người dùng tự cấu hình | Không dùng để gửi dữ liệu tới nhà phát triển |
| `RECORD_AUDIO`, `CAMERA` | Micro cho cuộc gọi thoại/video; camera chỉ cho cuộc gọi video | Chỉ xin khi người dùng bấm gọi hoặc kết nối máy chủ thật; demo không xin |
| `POST_NOTIFICATIONS` | Thông báo cuộc gọi đến, tin nhắn mới, cuộc gọi nhỡ, thông báo đang trực tuyến | Android 13+ |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE` | Service giữ WebSocket trực tuyến nền; type `specialUse` | Khai báo FGS `specialUse` trong Play Console |
| `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_CAMERA` | Nâng type FGS khi bắt đầu cuộc gọi lúc app đang mở để Android 11–16 không cắt micro/camera khi khoá màn hình/chuyển app; hạ về `specialUse` khi kết thúc | Khai báo FGS `microphone` và `camera`, kèm video demo và giải thích dưới đây |
| `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS` | Giữ kết nối nhận cuộc gọi/tin nhắn khi app chạy nền; người dùng có thể từ chối | Cần giải thích lý do trong App content; chỉ xin khi người dùng bấm **Tắt tối ưu pin** |
| `RECEIVE_BOOT_COMPLETED` | Tự bật lại trực tuyến nền sau khi khởi động lại máy nếu người dùng đã bật | Không bắt buộc cho review |
| `BLUETOOTH_CONNECT` | Chuyển cuộc gọi sang tai nghe/loa Bluetooth | Android 12+ |
| `familyvoip://connect?url=...` | Deep link mở app từ nút **Mở nhanh trong app** trên web add-on | Chỉ mở app và điền sẵn địa chỉ máy chủ |

### Mẫu giải thích Foreground Service (Play Console → App content → Foreground service)

- **Type `specialUse`**: giữ kết nối WebSocket tới máy chủ add-on của người dùng để nhận cuộc gọi đến, tin nhắn mới và cuộc gọi nhỡ khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm. Người dùng có thể tắt trong **Cài đặt → Gọi trên điện thoại → Trực tuyến nền**.
- **Type `microphone` + `camera`**: chỉ dùng trong thời gian cuộc gọi. Khi cuộc gọi bắt đầu lúc app đang hiển thị, service nâng type để Android 11+ không tắt micro/camera khi người dùng khoá màn hình hoặc chuyển sang app khác. Kết thúc cuộc gọi, service hạ về `specialUse`. Nếu quyền bị thiếu hoặc hệ thống không cho nâng type, app quay về `specialUse` và không crash.
- **Video demo cần quay**: màn hình đầu → **Dùng thử bản demo** (hoặc kết nối máy chủ thật) → gọi thoại → khoá màn hình/chuyển app vài giây → mở lại, micro vẫn hoạt động; gọi video để thấy type `camera`; kết thúc cuộc gọi; gửi tin nhắn khi app ở nền để thấy thông báo.

## 4. Data safety (gợi ý khai báo)

- Ứng dụng không có quảng cáo, không analytics, không SDK bên thứ ba, không gửi dữ liệu tới máy chủ của nhà phát triển.
- Dữ liệu gia đình (hồ sơ, tin nhắn, ảnh, lịch sử cuộc gọi) nằm trên máy chủ add-on do người dùng tự vận hành. App chỉ kết nối tới địa chỉ HTTPS do người dùng nhập.
- Dữ liệu demo chỉ nằm trên thiết bị, mất khi thoát demo hoặc xoá dữ liệu app.
- Quyền micro/camera dùng cho cuộc gọi; ảnh do người dùng chọn để gửi trong chat hoặc làm avatar.
- Cần điền đúng biểu mẫu Data safety trong Play Console theo các thông tin trên; không khai "không thu thập dữ liệu" nếu người dùng thật kết nối tới máy chủ của họ (dữ liệu do người dùng tự gửi tới server của họ).

## 5. Việc còn thiếu trước khi bấm gửi Play

- [ ] URL **chính sách quyền riêng tư** công khai (bắt buộc với mọi app; nội dung nên khớp mục 4).
- [ ] Email hỗ trợ / trang web hỗ trợ trong Store listing.
- [ ] Ảnh chụp màn hình (điện thoại + tablet), biểu tượng 512×512, ảnh feature 1024×500.
- [ ] Mô tả ngắn/dài, phân loại nội dung, đối tượng người dùng, quốc gia phát hành.
- [ ] Khai báo **Foreground service** (`specialUse`, `microphone`, `camera`) kèm video demo.
- [ ] Trả lời mục **Access to battery optimization** (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`).
- [ ] Tài khoản Play Console có quyền upload lên internal testing trước khi mở production.
- [ ] Upload `dist/family_voip-0.5.3-release.aab` (ký upload key `familyvoip-upload`, SHA-256 `95:1C:D5:EB:D4:1F:D6:C2:E7:46:F7:0C:10:8A:92:D7:1B:20:28:F3:DB:27:8E:25:4E:30:75:BA:FA:98:90:33`).

## 6. Ghi chú kỹ thuật cho người phát hành

- App Android 0.5.3 dùng SDK Android 0.5.1, add-on Family VoIP 0.5.3 (bump version đồng bộ; không đổi API/giao diện web/máy chủ trong bản này).
- AAB/APK được build bằng Gradle 8.14.3 + AGP 8.13.2, `compileSdk`/`targetSdk` 36, `minSdk` 24.
- Tests: `PLAY_STORE.md` này đi kèm bản build đã chạy kiểm tra giao diện demo headless (xem `CHANGELOG.md` 0.5.3); chưa chạy trên thiết bị/emulator Play thật trong lab.
- Không đưa mật khẩu keystore, token Play Console hoặc `keystore.properties` vào repo.
