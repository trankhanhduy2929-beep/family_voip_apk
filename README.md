# Gọi Gia Đình - APK & hướng dẫn sử dụng

Ứng dụng Android chính thức cho **Family VoIP - Gọi Gia Đình**, tổng đài gọi thoại, gọi video và nhắn tin nội bộ gia đình tự host trên Home Assistant.

- **Tải APK mới nhất:** [family_voip-android-0.5.3-release.apk](apk/family_voip-android-0.5.3-release.apk)
- **Trang phát hành:** [GitHub Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases/latest)
- **Kiểm tra mã băm:** [SHA256SUMS](SHA256SUMS)
- **Lịch sử phiên bản:** [CHANGELOG.md](CHANGELOG.md)
- **Hướng dẫn đưa lên Google Play (A–Z):** [PLAY_STORE.md](PLAY_STORE.md) · **Chính sách quyền riêng tư:** https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html

Phiên bản APK hiện tại: **0.5.3** (versionCode 8, Android 7.0 trở lên), ký bằng upload key phát hành. Add-on máy chủ khuyến nghị: **Family VoIP 0.5.3** (bump đồng bộ, không đổi máy chủ/giao thức).

> **Nâng cấp:** từ APK 0.4.0/0.5.0/0.5.1/0.5.2 cài đè trực tiếp lên 0.5.3, giữ nguyên dữ liệu và phiên đăng nhập. Người đang cài APK 0.2.0 (debug key cũ) cần gỡ bản 0.2.0 một lần rồi cài 0.5.3; dữ liệu trên add-on vẫn giữ nguyên.

---

## Mục lục

1. [Tính năng](#1-tính-năng)
2. [Yêu cầu hệ thống](#2-yêu-cầu-hệ-thống)
3. [Cài đặt add-on trên Home Assistant](#3-cài-đặt-add-on-trên-home-assistant)
4. [Cài đặt APK lên điện thoại](#4-cài-đặt-apk-lên-điện-thoại)
5. [Thiết lập lần đầu](#5-thiết-lập-lần-đầu)
6. [Bật quyền chạy nền và nhận cuộc gọi](#6-bật-quyền-chạy-nền-và-nhận-cuộc-gọi)
7. [Hướng dẫn sử dụng hằng ngày](#7-hướng-dẫn-sử-dụng-hằng-ngày)
8. [Gọi thoại và video](#8-gọi-thoại-và-video)
9. [Chat và nhóm trò chuyện](#9-chat-và-nhóm-trò-chuyện)
10. [Gọi từ xa qua 4G](#10-gọi-từ-xa-qua-4g)
11. [Cài đặt trong app](#11-cài-đặt-trong-app)
12. [Cập nhật, đăng xuất và gỡ cài đặt](#12-cập-nhật-đăng-xuất-và-gỡ-cài-đặt)
13. [Xử lý sự cố](#13-xử-lý-sự-cố)
14. [Bảo mật và quyền riêng tư](#14-bảo-mật-và-quyền-riêng-tư)
15. [Thông tin kỹ thuật](#15-thông-tin-kỹ-thuật)
16. [Lịch sử phiên bản](#16-lịch-sử-phiên-bản)

---

## 1. Tính năng

- **Gọi thoại và video WebRTC:** gọi trong LAN theo đường truyền trực tiếp P2P, độ trễ thấp; khi gọi khác mạng hoặc qua 4G, add-on tự hỗ trợ STUN và TURN.
- **Nhận cuộc gọi, tin nhắn mới và cuộc gọi nhỡ khi app không mở:** foreground service giữ kết nối WebSocket riêng và hiện thông báo thường trực “Gọi Gia Đình đang trực tuyến”. Điện thoại vẫn nhận thông báo khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm.
- **Thông báo tin nhắn mới và cuộc gọi nhỡ:** báo “Tin nhắn mới từ Mẹ” (hoặc tên nhóm), bấm vào mở đúng hội thoại; báo “Cuộc gọi nhỡ từ Bố” kèm nút **Gọi lại**.
- **Trả lời từ màn hình khoá:** thông báo cuộc gọi đến có chuông, rung và nút **Nghe máy**, **Trả lời video**, **Chỉ nghe**, **Từ chối**. Bấm trả lời sẽ mở app và kết nối cuộc gọi; bấm từ chối xử lý ngay trên service.
- **Điều khiển âm thanh cuộc gọi:** nút **Âm thanh** chuyển giữa loa ngoài, ống nghe, tai nghe có dây và Bluetooth (Android 12+).
- **Không bị cắt micro khi chạy nền (Android 12–16):** app dùng foreground service type `microphone`/`camera` trong lúc gọi; Cài đặt có bảng **Chạy nền & quyền micro** kiểm tra và sửa nhanh quyền micro/camera, tối ưu pin, hạn chế chạy nền, thông báo, toàn màn hình và tự khởi chạy ROM hãng.
- **Giao diện tối ưu theo thiết bị:** sidebar thu gọn trên tablet/laptop, thẻ gọi gọn 2 cột trên điện thoại, chat full màn hình khi mở hội thoại, Cài đặt chia cột cân bằng trên màn rộng và một cột trên điện thoại.
- **Kết nối nhanh bằng tên miền (0.5.1):** bấm **Mở nhanh trong app** trên trang cài đặt add-on để app tự điền máy chủ và kết nối qua liên kết `familyvoip://connect?...`; hoặc sao chép địa chỉ rồi bấm **Dán địa chỉ đã sao chép** ở màn hình đầu của app.
- **Dùng thử bản demo không cần máy chủ (0.5.3):** nút **Dùng thử bản demo (không cần máy chủ)** ở màn hình đầu mở giao diện thật với dữ liệu mẫu cục bộ: gọi thoại/video mô phỏng, chat có trả lời tự động, cuộc gọi đến thử, cài đặt. Không dùng mạng, không dùng micro/camera thật, không cần tài khoản; thanh **DEMO** ghi rõ dữ liệu mẫu và có nút **Thoát demo**. Dành cho người đánh giá Google Play và người mới cài app; chi tiết trong [PLAY_STORE.md](PLAY_STORE.md).
- **Sửa màn hình đen sau khi đăng nhập trên tablet Android 16 (0.5.2):** bỏ hiệu ứng blur `backdrop-filter` trên sidebar/bottom nav/modal và bỏ ép WebView vào hardware layer; giữ màu sắc thương hiệu, dùng nền gần đặc cho dễ đọc.
- **Tự bật lại sau khi khởi động lại máy:** service tự khôi phục nếu trực tuyến nền đang bật (trừ khi bị Force stop hoặc ROM chặn).
- **Quản lý thiết bị:** xem danh sách thiết bị đang đăng nhập và thu hồi phiên từ xa trong Cài đặt; token nền mã hoá bằng Android Keystore.
- **Tiết kiệm pin và kiểm tra cập nhật:** công tắc **Trực tuyến nền** trong Cài đặt để tắt hẳn kết nối nền khi cần; nút **Kiểm tra bản cập nhật** mở trang GitHub Releases.
- **Nhiều thiết bị:** cùng một hồ sơ có thể đăng nhập trên điện thoại và trình duyệt. Thiết bị nào trả lời trước sẽ nhận cuộc gọi, máy kia tự tắt chuông.
- **Chat gia đình:** chat chung cả nhà, chat riêng từng người, gửi ảnh, xem ảnh lớn, trạng thái đang nhập, đã gửi, đã xem, số tin chưa đọc và tải thêm tin cũ.
- **Nhóm trò chuyện tự tạo:** đặt tên, chọn biểu tượng, màu và thành viên. Người tạo hoặc quản trị trong nhóm đổi tên, thêm bớt thành viên, xoá nhóm; thành viên tự rời nhóm.
- **Hồ sơ gia đình:** tên gọi, vai trò, ảnh đại diện tải lên hoặc biểu tượng + màu, PIN 4–6 chữ số. Quản trị gia đình thêm, sửa, xoá người thân và đặt lại PIN.
- **Chống ồn và lọc âm:** WebRTC bật sẵn khử vọng, khử ồn, tự động tăng âm; thêm bộ lọc tiếng Việt với ba mức Tự động, Mạnh, Tắt.
- **Tự tối ưu băng thông:** tự giảm độ phân giải và bitrate video khi mạng yếu, ưu tiên giữ tiếng rõ.
- **Thông số cuộc gọi:** xem độ trễ, mất gói, tốc độ, độ phân giải và đường truyền đang là **Trực tiếp P2P** hay **Qua TURN (4G/NAT)**.
- **Tự tìm máy chủ trong LAN:** app phát gói UDP tới cổng 8096 và liệt kê add-on tìm thấy, không cần nhập địa chỉ IP.
- **Tự host, không quảng cáo:** không cần Google Play Services, không có tài khoản mạng xã hội, không gửi dữ liệu tới dịch vụ bên thứ ba.

---

## 2. Yêu cầu hệ thống

| Thành phần | Yêu cầu |
| --- | --- |
| Điện thoại | Android 7.0 (API 24) trở lên |
| Máy chủ | Home Assistant chạy add-on **Family VoIP - Gọi nội bộ gia đình** 0.5.3 (khuyến nghị) |
| Kiến trúc Home Assistant | `amd64` hoặc `aarch64` |
| Mạng trong nhà | Điện thoại và Home Assistant cùng Wi-Fi/LAN, hoặc cùng mạng Tailscale/WireGuard |
| Gọi ngoài mạng/4G | Điện thoại truy cập được HTTPS của add-on qua Internet/VPN; cấu hình thêm TURN nếu mạng dùng CGNAT hoặc NAT đối xứng |
| Quyền trên điện thoại | Micro, camera, thông báo, Bluetooth (khi dùng loa/tai nghe Bluetooth); nên tắt tối ưu pin cho app |

APK 0.5.3 dùng tốt nhất với add-on 0.5.3 (bản này không đổi giao thức; nút **Mở nhanh trong app** cần add-on 0.5.1 trở lên). Với add-on 0.5.0/0.4.0/0.3.0, app vẫn nhận cuộc gọi và tin nhắn nhưng thiếu nút mở nhanh từ web và có thể dùng tên nhóm dự phòng. Người đang cài APK 0.2.0 ký debug key cần gỡ bản cũ một lần trước khi cài 0.5.3.

---

## 3. Cài đặt add-on trên Home Assistant

1. Mở Home Assistant → **Settings → Add-ons → Add-on Store**.
2. Bấm menu ba chấm → **Repositories**, thêm địa chỉ:

   ```text
   https://github.com/trankhanhduy2929-beep/my_hass_addon_public
   ```

3. Tải lại cửa hàng, tìm và cài **Family VoIP - Gọi nội bộ gia đình**.
4. Bấm **Start**, bật **Show in sidebar** nếu cần, rồi mở **Gọi Gia Đình** ở thanh bên Home Assistant.
5. Lần đầu mở giao diện: đặt tên gia đình, tên của bạn, biểu tượng, màu và PIN quản trị nếu muốn → **Vào nhà**.
6. Vào **Cài đặt → Người thân trong nhà → Thêm người thân** để tạo hồ sơ cho các thành viên khác.

### Cổng mạng của add-on

| Cổng | Giao thức | Mục đích |
| --- | --- | --- |
| 8095 | TCP | Web/API HTTP cho ingress Home Assistant |
| 8443 | TCP | Web/API và WebSocket HTTPS cho app Android, trình duyệt dùng micro/camera |
| 8096 | UDP | App Android tự dò máy chủ trong LAN |

App Android cần truy cập được HTTPS tới add-on. Trong LAN, dùng `https://<IP-HA>:8443`. Khi dùng 4G, dùng địa chỉ HTTPS công khai của add-on (qua Cloudflare Tunnel, reverse proxy, Tailscale hoặc mở cổng an toàn). Chi tiết tuỳ chọn STUN/TURN và cấu hình add-on nằm tại [README add-on Family VoIP](https://github.com/trankhanhduy2929-beep/my_hass_addon_public/tree/main/family_voip).

---

## 4. Cài đặt APK lên điện thoại

1. Tải file [family_voip-android-0.5.3-release.apk](apk/family_voip-android-0.5.3-release.apk) hoặc tải từ [GitHub Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases/latest).
2. Nếu muốn kiểm tra file tải về, so sánh mã SHA-256 với nội dung [SHA256SUMS](SHA256SUMS):

   ```text
   238bfb51e78261ff6e1ad28ae21a57b4aafb76071389379f6127caf761d1199f  family_voip-android-0.5.3-release.apk
   ```

   Trên điện thoại có thể dùng app kiểm tra checksum, hoặc trên máy tính chạy `sha256sum family_voip-android-0.5.3-release.apk`.
3. Mở file APK trên điện thoại. Nếu Android hỏi, cho phép trình quản lý tệp/trình duyệt **cài đặt ứng dụng không xác định**.
4. Bấm **Cài đặt**. Bản 0.5.3 cài đè trực tiếp lên 0.4.0/0.5.0/0.5.1/0.5.2, giữ nguyên dữ liệu app và phiên đăng nhập. Nếu máy đang cài APK 0.2.0 (debug key cũ), gỡ bản 0.2.0 trước rồi cài 0.5.3; dữ liệu trên add-on không bị xoá.

---

## 5. Thiết lập lần đầu

1. Mở app **Gọi Gia Đình**.
2. Chọn máy chủ:
   - Bấm **Tìm máy chủ trong LAN**, đợi vài giây rồi chọn máy chủ hiện ra. Cách này dùng gói UDP 8096 và tự lấy đúng IP nguồn của add-on.
   - Hoặc nhập tay địa chỉ HTTPS, ví dụ `https://192.168.1.222:8443` (thay bằng IP Home Assistant của bạn), rồi bấm **Kết nối**.
   - Khi dùng ngoài nhà/4G, nhập địa chỉ HTTPS công khai của add-on, ví dụ `https://family.tenmien-cua-ban.vn` hoặc địa chỉ Tailscale `https://100.x.x.x:8443`.
3. Lần đầu kết nối HTTPS tự ký, WebView hiện cảnh báo chứng chỉ. Chỉ tiếp tục khi đúng địa chỉ máy chủ nhà; app chỉ bỏ qua lỗi chứng chỉ cho đúng máy chủ đã cấu hình, không bỏ qua cho trang khác.
4. Cấp quyền **Micro**, **Camera** và **Thông báo**. Trên Android 13 trở lên, quyền Thông báo là bắt buộc để thấy thông báo trực tuyến và cuộc gọi đến.
5. Chọn hồ sơ của bạn. Nếu hồ sơ có PIN, nhập PIN để vào nhà. Nếu đây là lần đầu hệ thống chưa có ai, tạo tài khoản quản trị trong giao diện web hoặc mở add-on trước để thiết lập.
6. Sau khi đăng nhập, app tự bật service nền và hiện thông báo **“Gọi Gia Đình đang trực tuyến”**. Đây là dấu hiệu app sẵn sàng nhận cuộc gọi.

> **Đổi máy chủ hoặc tải lại app:** vào **Cài đặt → Gọi trên điện thoại → Đổi máy chủ** hoặc **Tải lại app**. Đổi máy chủ sẽ tắt phiên trực tuyến nền hiện tại cho tới khi bạn kết nối và đăng nhập lại.

---

## 5.1. Kết nối nhanh bằng tên miền riêng (4G, ngoài LAN)

Tên miền đang trỏ vào Home Assistant (ví dụ `https://home.example.com`) không dùng trực tiếp cho app được vì đó là giao diện Home Assistant, không phải add-on. Hãy tạo một **subdomain** trỏ vào add-on:

1. Trong Cloudflare Tunnel của Home Assistant (hoặc reverse proxy Nginx/Caddy), thêm public hostname như `voip.example.com` → service `https://<IP-HA>:8443` (No TLS Verify, bật WebSocket). Không bật Cloudflare Access/login cho hostname này. Giữ nguyên tên miền chính cho Home Assistant.
2. Trong Home Assistant → add-on Family VoIP → **Cấu hình** → đặt `public_url` = `voip.example.com` (add-on tự thêm `https://`) → lưu và khởi động lại add-on.
3. Trên điện thoại đã cài app: mở giao diện Gọi Gia Đình → **Cài đặt → Gọi trên điện thoại** → bấm **Mở nhanh trong app** (hoặc bấm biểu tượng điện thoại cạnh địa chỉ LAN). App tự điền máy chủ và kết nối. Không bấm được liên kết thì bấm **Sao chép địa chỉ** rồi mở app lần đầu và bấm **Dán địa chỉ đã sao chép**.
4. Trong nhà có thể bấm **Tìm máy chủ trong LAN** như trước; app nhớ máy chủ nên các lần sau chỉ cần chọn hồ sơ.

---

## 5.2. Dùng thử bản demo (không cần máy chủ)

Người đánh giá Google Play hoặc người mới cài app có thể xem toàn bộ giao diện mà chưa cần Home Assistant:

1. Mở app. Ở màn hình nhập máy chủ, bấm **Dùng thử bản demo (không cần máy chủ)**.
2. App mở giao diện Gọi Gia Đình thật với dữ liệu mẫu nằm trên máy: gia đình Demo, 5 thành viên, nhóm Nấu Ăn, chat riêng, lịch sử cuộc gọi và cài đặt.
3. Thử gửi tin nhắn (có trả lời tự động), gọi thoại/video, đổi lọc ồn/đường âm thanh, xem thông số, thêm người thân, tạo nhóm, gửi ảnh. Nút **Gọi đến thử** trên thanh **DEMO** mô phỏng cuộc gọi đến.
4. Bấm **Thoát demo** (hoặc Back khi đang ở trang Gọi nhanh) để về màn hình nhập máy chủ.

Bản demo không gọi mạng, không dùng micro/camera thật, không bật service nền và không cần quyền Android. Dữ liệu mẫu chỉ nằm trong phiên demo, ở origin riêng nên không đụng máy chủ thật. Hướng dẫn cho Play Console nằm trong [PLAY_STORE.md](PLAY_STORE.md).

---

## 6. Bật quyền chạy nền và nhận cuộc gọi

APK 0.5.0 dùng foreground service với thông báo thường trực. Service mở một WebSocket riêng tới add-on, đổ chuông cuộc gọi đến, báo tin nhắn mới, báo cuộc gọi nhỡ kèm nút **Gọi lại** và phối hợp với WebView để kết nối cuộc gọi. Khi app đang mở, service nhả wake lock/Wi-Fi lock; khi chạy nền, service giữ kết nối để không bỏ lỡ cuộc gọi. Công tắc **Trực tuyến nền** trong Cài đặt tắt hẳn service nền khi bạn muốn tiết kiệm pin.

**Không bị cắt micro trên Android 12–16:** khi cuộc gọi bắt đầu lúc app đang mở, service tự nâng foreground service type thêm `microphone` (và `camera` nếu gọi video) để hệ thống không tắt tiếng khi bạn chuyển app hoặc khoá màn hình; kết thúc cuộc gọi service hạ về `specialUse`. Cuộc gọi vẫn giữ micro kể cả khi công tắc **Trực tuyến nền** đang tắt. Nếu Android 15/16 hoặc ROM hãng chặn tự bật lại sau reboot, app hiện thông báo **“Trực tuyến nền chưa tự bật lại”** để bạn mở app.

### Bắt buộc kiểm tra

1. **Bảng Chạy nền & quyền micro:** mở **Cài đặt → Gọi trên điện thoại**. Bảng này hiển thị trạng thái Micro, Camera, Tối ưu pin, Chạy nền, Thông báo và Toàn màn hình cuộc gọi, kèm nút sửa nhanh từng mục (và nút **Mở cài đặt tự khởi chạy (ROM hãng)** nếu máy có).
2. **Quyền micro & camera:** bấm **Cấp quyền** ở mục Micro (bắt buộc để gọi và giữ tiếng khi khoá màn hình) và Camera (cho gọi video). Nếu Android không hiện hộp thoại, bấm **Cài đặt ứng dụng** để bật quyền thủ công.
3. **Tối ưu pin:** bấm **Tắt tối ưu** để xin miễn tối ưu pin, hoặc vào Cài đặt hệ thống → Pin → **Không tối ưu hoá / Unrestricted** cho Gọi Gia Đình. Một số hãng như Xiaomi, OPPO, vivo, Samsung còn có mục tự khởi chạy và khoá app gần đây; nên cho phép app chạy nền và khoá app trong đa nhiệm.
4. **Chạy nền bị hạn chế:** nếu mục **Chạy nền** báo *Đang bị hạn chế*, bấm **Mở cài đặt** → Pin → chọn **Không hạn chế**.
5. **Thông báo (Android 13+):** bảo đảm mục **Thông báo** báo *Đã cấp*; nếu chưa, bấm **Bật** để mở cài đặt thông báo.
6. **Toàn màn hình (Android 14+):** nếu mục **Toàn màn hình cuộc gọi** chưa bật, bấm **Bật**. Khi chưa bật, cuộc gọi vẫn đổ chuông và hiện thẻ thông báo đầu màn hình để trả lời, nhưng màn hình khoá có thể không tự sáng.
7. **Bluetooth:** lần đầu chọn đường tiếng Bluetooth trong cuộc gọi, đồng ý quyền **Thiết bị lân cận/Bluetooth** (Android 12+).
8. **Không chọn Force stop:** nếu bạn vào Cài đặt hệ thống và bấm **Force stop**, service sẽ dừng và không tự bật lại sau reboot cho tới khi mở app. Vuốt app khỏi đa nhiệm thì service vẫn tiếp tục chạy. Khi khởi động lại điện thoại bình thường, service tự bật lại nếu **Trực tuyến nền** đang bật; Android 15/16 hoặc một số ROM hãng có thể chặn — khi đó app hiện thông báo nhắc mở app.

### Cách thử

1. Đăng nhập một tài khoản khác trên điện thoại/trình duyệt thứ hai.
2. Khoá màn hình điện thoại hoặc vuốt app Gọi Gia Đình khỏi đa nhiệm.
3. Gọi thoại hoặc video từ tài khoản kia.
4. Điện thoại phải đổ chuông, rung và hiện thông báo cuộc gọi đến với các nút trả lời/từ chối.
5. Bấm **Nghe máy** hoặc **Trả lời video**: app mở lại, khôi phục lời mời gọi và kết nối cuộc gọi. Bấm **Từ chối**: cuộc gọi kết thúc ngay, máy gọi báo bị từ chối.

### Những trường hợp app không nhận cuộc gọi

- Bạn bấm **Force stop** app hoặc điện thoại vừa khởi động lại và chưa mở lại app.
- Bạn đã **Đăng xuất** khỏi app; service dừng và token lưu nền bị xoá.
- Điện thoại mất mạng hoặc không truy cập được địa chỉ HTTPS của add-on.
- ROM hãng tắt service dù đã tắt tối ưu pin; hãy kiểm tra lại quyền chạy nền, tự khởi chạy và khoá app.
- Bạn dùng **iPhone**, trình duyệt web hoặc **Home Assistant Companion**: các nền tảng này không có service nền kiểu APK Android, nên chỉ nhận cuộc gọi khi trang Gọi Gia Đình còn mở và giữ được WebSocket.

Service giữ CPU và Wi-Fi tỉnh liên tục nên tốn pin hơn app thường. Khi không cần trực tuyến cả ngày, bạn có thể đăng xuất hoặc Force stop app rồi mở lại khi cần.

---

## 7. Hướng dẫn sử dụng hằng ngày

App có ba mục chính ở thanh điều hướng dưới (hoặc thanh bên trên màn hình rộng):

- **Gọi nhanh:** danh sách thẻ người thân với avatar, trạng thái và các nút gọi.
- **Tin nhắn:** chat gia đình, chat riêng và các nhóm tự tạo.
- **Cài đặt:** người thân, hồ sơ, âm thanh, PIN, thông tin gọi 4G và cài đặt app.

Các trạng thái người thân:

| Trạng thái | Ý nghĩa |
| --- | --- |
| Đang ở nhà | Có ít nhất một thiết bị đang kết nối, có thể gọi được |
| Vắng nhà | Không có thiết bị nào kết nối |
| Đang đổ chuông | Đang có cuộc gọi đến chờ trả lời |
| Đang bận gọi | Đang trong cuộc gọi khác |

Nút **Back** của Android ưu tiên đóng ảnh lớn, modal hoặc luồng chat đang mở. Khi không còn lớp nào, app chuyển xuống nền thay vì thoát hẳn để giữ cuộc gọi và kết nối.

---

## 8. Gọi thoại và video

### Gọi đi

1. Mở tab **Gọi nhanh**.
2. Trên thẻ người thân:
   - Bấm thân thẻ hoặc nút điện thoại để gọi thoại.
   - Bấm nút camera để gọi video.
   - Bấm nút bong bóng để mở chat riêng.
3. Chờ máy kia đổ chuông. Nút trên màn hình cuộc gọi cho phép huỷ trước khi máy kia nhận.

### Cuộc gọi đến

- Trong app: màn hình cuộc gọi đến hiện tên, avatar, loại cuộc gọi và các nút **Từ chối**, **Nghe máy**, **Trả lời video**, **Chỉ nghe** (video call).
- Ngoài app hoặc màn hình khoá: dùng nút trên thông báo cuộc gọi đến.
- **Chỉ nghe** với cuộc gọi video sẽ nhận cuộc gọi ở dạng thoại và tắt camera hai phía.

### Trong cuộc gọi

- Bật/tắt micro, bật/tắt camera (với cuộc gọi video).
- Chọn nhanh chế độ lọc ồn: **Tự động**, **Mạnh**, **Tắt**.
- Bấm chip chất lượng để mở bảng thông số: độ trễ, mất gói, tốc độ vào/ra, độ phân giải video, đường truyền **Trực tiếp P2P** hoặc **Qua TURN (4G/NAT)**.
- Bấm nút gác máy màu đỏ để kết thúc cuộc gọi.

Nếu vô tình vuốt app khỏi đa nhiệm khi đang trong cuộc gọi, WebView bị đóng và service gửi tín hiệu kết thúc cuộc gọi tới add-on để máy kia không bị treo. Nếu chỉ đang đổ chuông, service vẫn tiếp tục đổ chuông và cho phép trả lời từ thông báo.

---

## 9. Chat và nhóm trò chuyện

- **Nhóm gia đình:** mở tab **Tin nhắn**, chọn nhóm mang tên gia đình để nhắn với tất cả thành viên.
- **Chat riêng:** bấm nút bong bóng trên thẻ người thân hoặc chọn tên người đó trong danh sách hội thoại. Tin nhắn riêng chỉ người gửi và người nhận thấy.
- **Gửi ảnh:** bấm nút đính kèm ảnh trong khung soạn tin, chọn ảnh từ trình chọn tệp của Android. Ảnh được lưu dưới tên ngẫu nhiên trên add-on. Giới hạn mặc định 8 MB mỗi ảnh.
- **Tạo nhóm:** bấm nút **+** trong mục Tin nhắn, nhập tên, chọn biểu tượng, màu và đánh dấu thành viên, rồi lưu.
- **Quản lý nhóm:** bấm nút thông tin nhóm ở đầu khung chat. Người tạo nhóm hoặc quản trị gia đình đang ở trong nhóm đổi tên, màu, thêm/bớt thành viên hoặc xoá nhóm. Thành viên khác bấm **Rời nhóm** để rời. Nếu người tạo rời nhóm, quyền người tạo chuyển cho thành viên còn lại.
- **Đã xem:** chỉ hiển thị trong chat riêng khi thiết bị kia đã mở hội thoại. Chat nhóm có số tin chưa đọc riêng cho từng người.
- **Tải tin cũ:** bấm nút tải thêm ở đầu khung chat khi còn tin nhắn cũ.

Xoá một người thân khỏi gia đình sẽ tự gỡ họ khỏi các nhóm; nhóm không còn thành viên nào sẽ bị xoá.

---

## 10. Gọi từ xa qua 4G

Cuộc gọi từ xa cần hai đường:

1. **Tín hiệu:** điện thoại phải mở được HTTPS của add-on. Dùng địa chỉ công khai (Cloudflare Tunnel, reverse proxy, Tailscale hoặc mở cổng 8443 an toàn) và nhập địa chỉ đó vào app khi thiết lập hoặc đổi máy chủ.
2. **Tiếng và hình:** add-on tự cung cấp STUN mặc định (Google, Cloudflare) để hai bên tìm đường đi trực tiếp. Nếu mạng dùng CGNAT hoặc NAT đối xứng làm cuộc gọi kẹt ở trạng thái đang kết nối, cấu hình TURN trong tuỳ chọn add-on:
   - TURN riêng: `turn_url` cùng `turn_username`/`turn_password`, hoặc `turn_secret` kiểu coturn `use-auth-secret`.
   - Cloudflare TURN: `cf_turn_key_id` + `cf_turn_secret`.

Trong cuộc gọi, mở bảng thông số để xem đường truyền đang là **Trực tiếp P2P** hay **Qua TURN (4G/NAT)**. Tiếng và hình luôn được WebRTC mã hoá đầu cuối bằng DTLS-SRTP; TURN chỉ chuyển tiếp gói đã mã hoá. Xem chi tiết từng tuỳ chọn tại [README add-on](https://github.com/trankhanhduy2929-beep/my_hass_addon_public/tree/main/family_voip).

Service nền cũng dùng chính địa chỉ máy chủ đã nhập, nên điện thoại cần gọi được HTTPS tới add-on thì mới giữ được trạng thái trực tuyến khi ở ngoài nhà.

---

## 11. Cài đặt trong app

### Người thân trong nhà

Quản trị gia đình thấy nút **Thêm người thân**, nút sửa và nút xoá trên từng người. Mỗi hồ sơ gồm tên, vai trò, biểu tượng hoặc ảnh tải lên, màu riêng, PIN và quyền quản trị. Quản trị đổi được tên nhà.

### Hồ sơ của bạn

Đổi tên hiển thị, vai trò, biểu tượng, màu, tải ảnh đại diện hoặc bỏ ảnh. Thành viên thường tự đổi PIN cần nhập PIN hiện tại; quản trị gia đình đổi PIN của mình không cần PIN cũ. Quản trị vẫn đặt lại được PIN của người khác.

### Âm thanh & cuộc gọi

Chọn lọc ồn mặc định, bật/tắt tự tối ưu băng thông, nghe thử chuông và xem thông tin gọi 4G (STUN hoặc TURN đang bật).

### PIN

Đặt, đổi hoặc bỏ PIN hồ sơ. PIN gồm 4–6 chữ số. Nếu quên PIN, nhờ quản trị gia đình khác đặt lại.

### Thiết bị đang đăng nhập

Hiển thị các thiết bị/trình duyệt đang đăng nhập vào hồ sơ của bạn (quản trị gia đình thấy toàn bộ thiết bị của gia đình), kèm tên thiết bị và thời gian dùng gần nhất. Bấm nút thu hồi cạnh thiết bị lạ để đăng xuất thiết bị đó ngay; thiết bị bị thu hồi sẽ phải đăng nhập lại.

### Gọi trên điện thoại

Hiển thị địa chỉ LAN, địa chỉ ngoài mạng (nếu add-on cấu hình `public_url`), trạng thái chạy nền, công tắc **Trực tuyến nền**, các nút **Quyền thông báo**, **Toàn màn hình**, **Tối ưu pin** khi có quyền chưa bật. Ngoài ra có **Đổi máy chủ**, **Tải lại app** và **Kiểm tra bản cập nhật**.

### Về tổng đài này

Hiển thị phiên bản add-on, thành viên, thông tin bảo mật và nút **Đăng xuất**.

---

## 12. Cập nhật, đăng xuất và gỡ cài đặt

### Cập nhật APK

Bấm **Kiểm tra bản cập nhật** trong **Cài đặt → Gọi trên điện thoại** để mở trang Releases, hoặc tải APK mới trong [Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases) rồi cài đè. Từ bản 0.4.0, các bản APK chính thức dùng chung upload key phát hành nên cài đè giữ nguyên dữ liệu app và phiên đăng nhập. Bản 0.5.3 cài đè trực tiếp lên 0.4.0/0.5.0/0.5.1/0.5.2. APK 0.2.0 (debug key cũ) phải gỡ một lần trước khi cài 0.5.3.

Khi add-on được nâng cấp, mở lại app hoặc bấm **Tải lại app** để tải giao diện mới.

### Đăng xuất

Vào **Cài đặt → Về tổng đài này → Đăng xuất**. App gửi yêu cầu huỷ phiên tới add-on, xoá token khỏi thiết bị và tắt service nền. Dữ liệu gia đình trên Home Assistant vẫn giữ nguyên. Nếu làm mất điện thoại, vào **Cài đặt → Thiết bị đang đăng nhập** trên thiết bị khác để thu hồi phiên đó.

### Gỡ cài đặt

Gỡ app khỏi điện thoại sẽ xoá dữ liệu cục bộ của app và dừng service nền. Hồ sơ, tin nhắn, ảnh và nhóm trên add-on không bị xoá.

### Sao lưu dữ liệu

Toàn bộ dữ liệu gia đình nằm trong `/data` của add-on: `family_voip.db`, thư mục `uploads/` và chứng chỉ TLS trong `tls/`. Dùng tính năng backup của Home Assistant để sao lưu add-on.

---

## 13. Xử lý sự cố

| Hiện tượng | Cách xử lý |
| --- | --- |
| Không tìm thấy máy chủ trong LAN | Kiểm tra điện thoại cùng Wi-Fi với Home Assistant, router không bật AP/Client Isolation, add-on đã map cổng `8096/udp`; nhập tay `https://<IP-HA>:8443`. |
| WebView báo lỗi chứng chỉ | Chỉ tiếp tục với đúng địa chỉ máy chủ nhà. Nếu đổi IP/tên miền, dùng **Đổi máy chủ** để nhập địa chỉ mới. |
| Muốn xem app mà chưa có máy chủ / gửi Google Play review | Bấm **Dùng thử bản demo (không cần máy chủ)** ở màn hình nhập máy chủ. Bản demo chạy cục bộ, dữ liệu mẫu, không cần mạng hay quyền; xem [PLAY_STORE.md](PLAY_STORE.md). |
| Màn hình đen sau khi đăng nhập trên tablet Android 16 | Cập nhật add-on 0.5.3 và APK 0.5.3 (bỏ `backdrop-filter` + bỏ ép hardware layer WebView). Nếu vẫn còn, gửi tên máy và phiên bản **Android System WebView** trong Cài đặt → Ứng dụng để kiểm tra tiếp. |
| App không đổ chuông hoặc không báo tin nhắn/cuộc gọi nhỡ khi đóng | Mở **Cài đặt → Gọi trên điện thoại → Chạy nền & quyền micro** xem mục nào đang thiếu và bấm nút sửa; kiểm tra công tắc **Trực tuyến nền** đang bật; kiểm tra kênh thông báo **Tin nhắn mới** và **Cuộc gọi nhỡ** không bị tắt; không chọn Force stop. |
| Micro bị tắt khi khoá màn hình hoặc chuyển app (Android 12–16) | Cập nhật APK 0.5.3 trở lên; cấp quyền **Micro**; trong bảng **Chạy nền & quyền micro** bật **Tắt tối ưu pin** và mở **Tự khởi chạy** nếu ROM có; kiểm tra mục **Chạy nền** không báo bị hạn chế. |
| Không tự bật lại sau khi khởi động lại máy | Nếu thấy thông báo **“Trực tuyến nền chưa tự bật lại”**, bấm vào để mở app và bật lại; kiểm tra công tắc **Trực tuyến nền**, tối ưu pin và mục **Tự khởi chạy** của ROM. Android 15/16 hoặc ROM hãng có thể chặn khởi động service nền sau reboot. |
| Không chuyển được sang loa/tai nghe Bluetooth | Đồng ý quyền **Thiết bị lân cận/Bluetooth** khi được hỏi; kiểm tra thiết bị Bluetooth đã kết nối trong Cài đặt hệ thống. |
| Bấm thông báo tin nhắn không mở đúng hội thoại | Cần add-on 0.4.0 trở lên để có thông tin hội thoại; kiểm tra app còn đăng nhập đúng hồ sơ. |
| Service nền tự tắt sau một lúc | Tắt tối ưu pin, cho phép tự khởi chạy và khoá app trong đa nhiệm (đặc biệt trên Xiaomi, OPPO, vivo, Samsung). |
| Không có chuông nhưng vẫn thấy cuộc gọi | Kiểm tra âm lượng chuông/thông báo, chế độ im lặng hoặc Không làm phiền của điện thoại. |
| Android 14 không tự sáng màn hình khoá | Vào **Cài đặt → Gọi trên điện thoại → Toàn màn hình** và bật quyền, hoặc mở khoá rồi trả lời từ thẻ thông báo. |
| Gọi 4G kẹt ở “Đang kết nối” | Kiểm tra điện thoại mở được HTTPS của add-on qua 4G; cấu hình TURN riêng hoặc Cloudflare TURN trong add-on; xem đường truyền trong bảng thông số cuộc gọi. |
| Không kết nối được cuộc gọi dù thấy online | Kiểm tra UDP giữa hai mạng, tắt AP isolation hoặc dùng TURN; thử gọi trong cùng Wi-Fi trước. |
| Trình duyệt LAN không có micro/camera | Dùng `https://<IP-HA>:8443` hoặc mở qua thanh bên Home Assistant. Trên trình duyệt, chạm nhẹ màn hình một lần nếu chưa nghe thấy tiếng do chính sách autoplay. |
| Không thấy nút tạo nhóm | Cần ít nhất một người thân khác trong nhà; nút **+** nằm ở đầu cột Tin nhắn. |
| Quên PIN | Nhờ quản trị gia đình khác đặt lại PIN trong **Người thân trong nhà**. |
| Cài APK báo chữ ký khác | Gỡ bản đang cài (ví dụ APK 0.2.0 debug key) rồi cài lại APK 0.5.3 chính thức từ repo này. |
| Đổi máy chủ xong không nhận cuộc gọi | Sau khi đổi máy chủ, đăng nhập lại để app bật service nền với địa chỉ mới. |

---

## 14. Bảo mật và quyền riêng tư

- **Dữ liệu tự host:** hồ sơ, nhóm, tin nhắn, ảnh và lịch sử cuộc gọi nằm trên add-on trong Home Assistant của bạn.
- **Media WebRTC:** tiếng và hình truyền trực tiếp P2P khi có thể; khi dùng TURN, gói đã mã hoá đi qua TURN và TURN không đọc được nội dung.
- **STUN công khai:** add-on dùng STUN của Google/Cloudflare để tìm địa chỉ công khai. Không có tài khoản hay dữ liệu gia đình nào gửi tới các máy chủ này.
- **PIN:** lưu dưới dạng băm PBKDF2-SHA256, không lưu PIN gốc.
- **Phiên đăng nhập:** trình duyệt/WebView lưu token trong localStorage; app Android lưu token nền dưới dạng mã hoá AES-GCM bằng khoá trong Android Keystore. Token không ghi ra log, bị xoá khi đăng xuất hoặc phiên hết hạn. Mục **Thiết bị đang đăng nhập** cho phép thu hồi phiên từ xa.
- **TLS:** app chấp nhận chứng chỉ tự ký của add-on cho đúng máy chủ đã cấu hình. Service nền chỉ kết nối tới đúng host đó.
- **Không quảng cáo, không analytics:** app không chứa SDK quảng cáo, không dùng Google Play Services.
- **Quyền ứng dụng:** micro và camera để gọi (kể cả khi khoá màn hình, qua foreground service type `microphone`/`camera`); thông báo để báo cuộc gọi, tin nhắn, cuộc gọi nhỡ; Bluetooth để chọn loa/tai nghe Bluetooth; dịch vụ nền và xin miễn tối ưu pin để giữ kết nối; toàn màn hình để mở cuộc gọi trên màn hình khoá; nhận khởi động lại máy để tự bật lại trực tuyến nền; mạng và Wi-Fi để kết nối máy chủ.

---

## 15. Thông tin kỹ thuật

| Hạng mục | Giá trị |
| --- | --- |
| Tên ứng dụng | Gọi Gia Đình |
| Package | `vn.vndns.familyvoip` |
| Phiên bản APK | 0.5.3 (versionCode 8) |
| Android tối thiểu | 7.0 (API 24) |
| SDK biên dịch / đích | 36 |
| Kích thước APK | khoảng 480 KB (491.056 bytes, đã gồm giao diện demo) |
| SHA-256 APK | `238bfb51e78261ff6e1ad28ae21a57b4aafb76071389379f6127caf761d1199f` |
| Khoá ký | Upload key phát hành `CN=Family VoIP, O=Family VoIP, C=VN` (cố định cho các bản 0.4.x/0.5.x) |
| Add-on đi kèm | Family VoIP 0.5.3 cho Home Assistant (`amd64`, `aarch64`); bump đồng bộ, không đổi máy chủ |
| Giao thức tín hiệu | HTTPS/WSS tới add-on, WebSocket `/ws?device=android-bg` cho service nền |

### Quyền Android được khai báo

- `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`: kết nối máy chủ và giữ Wi-Fi khi chạy nền.
- `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`: gọi video, gọi thoại và định tuyến âm thanh.
- `BLUETOOTH` (tối đa API 30), `BLUETOOTH_CONNECT`: chọn loa/tai nghe Bluetooth trong cuộc gọi.
- `VIBRATE`: rung khi có cuộc gọi đến.
- `WAKE_LOCK`: giữ CPU tỉnh khi service chạy nền để không bỏ lỡ cuộc gọi.
- `POST_NOTIFICATIONS`: hiện thông báo trực tuyến, cuộc gọi, tin nhắn mới và cuộc gọi nhỡ trên Android 13+.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`, `FOREGROUND_SERVICE_MICROPHONE`, `FOREGROUND_SERVICE_CAMERA`: chạy service nền giữ kết nối nhận cuộc gọi và giữ micro/camera khi đang gọi mà app xuống nền.
- `USE_FULL_SCREEN_INTENT`: mở màn hình cuộc gọi trên màn hình khoá khi hệ thống cho phép.
- `RECEIVE_BOOT_COMPLETED`: tự bật lại trực tuyến nền sau khi khởi động lại máy.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`: mở hộp thoại xin miễn tối ưu pin để ROM không ngủ kết nối/cắt micro.

---

## 16. Lịch sử phiên bản

### APK 0.5.3

- **Chế độ demo cho Google Play review:** nút **Dùng thử bản demo (không cần máy chủ)** mở giao diện thật với dữ liệu mẫu cục bộ (gia đình Demo, 5 thành viên, nhóm, tin nhắn, lịch sử cuộc gọi, hồ sơ, cài đặt); mock REST/WebSocket/native/WebRTC ngay trong WebView.
- Demo gửi tin có trả lời tự động; gọi thoại/video mô phỏng bằng canvas (không dùng micro/camera thật); nút **Gọi đến thử** mô phỏng cuộc gọi đến; thanh **DEMO** có nút **Thoát demo** để về màn hình máy chủ. Không gọi mạng, không xin quyền, không bật service nền.
- Thêm/sửa thành viên, đổi tên nhà, tạo/sửa/xoá nhóm, gửi ảnh, đổi PIN, đăng xuất và chọn lại hồ sơ đều hoạt động trong demo.
- `versionCode` 8, `versionName` 0.5.3, ký cùng upload key, cài đè 0.4.0/0.5.0/0.5.1/0.5.2; SDK Android giữ 0.5.1; add-on bump 0.5.3 (không đổi máy chủ).
- Kèm [PLAY_STORE.md](PLAY_STORE.md): App access, khai báo FGS/quyền, data safety và checklist trước khi gửi Play.

### APK 0.5.2

- **Sửa màn hình đen sau khi đăng nhập trên tablet Android 16:** bỏ toàn bộ `backdrop-filter` (sidebar, bottom nav, modal, nút gọi) và dùng nền gần đặc `--surface-glass` 0.96; SDK Android 0.5.1 bỏ ép `WebView.setLayerType(LAYER_TYPE_HARDWARE)` (dùng layer mặc định).
- Bỏ `fitsSystemWindows` trùng với xử lý insets edge-to-edge trên Android 16.
- `versionCode` 7, `versionName` 0.5.2; ký cùng upload key, cài đè trực tiếp lên 0.4.0/0.5.0/0.5.1; giữ nguyên dữ liệu, cấu hình và giao thức.
- Dùng tốt nhất với add-on Family VoIP 0.5.2.

### APK 0.5.1

- **Cấu hình nhanh bằng tên miền:** nhận liên kết `familyvoip://connect?url=...` từ nút **Mở nhanh trong app** trên web Cài đặt (add-on 0.5.1) để tự điền máy chủ và kết nối ngay.
- Thêm nút **Dán địa chỉ đã sao chép** ở màn hình máy chủ: tự tách URL HTTPS từ clipboard, chuẩn hoá và kết nối.
- Thêm hướng dẫn tạo subdomain trỏ add-on HTTPS 8443 và đặt `public_url` để dùng ngoài LAN/4G ổn định.
- `versionCode` 6, `versionName` 0.5.1, ký cùng upload key và cài đè trực tiếp lên 0.4.0/0.5.0; không đổi SDK 0.5.0 hay dữ liệu.

### APK 0.5.0

- **Sửa lỗi Android 12–16 cắt micro/chặn chạy nền:** foreground service khai báo `specialUse|microphone|camera`; khi gọi, service nâng type để giữ micro (và camera nếu video) lúc khoá màn hình/chuyển app, hạ về `specialUse` khi kết thúc; cuộc gọi vẫn giữ FGS micro khi tắt **Trực tuyến nền**. Bọc an toàn khi hệ thống chặn khởi động nền; `BootReceiver` nhắc mở app nếu bị Android 15/16/ROM chặn.
- **Bảng Chạy nền & quyền micro:** kiểm tra trạng thái micro, camera, tối ưu pin, hạn chế chạy nền, thông báo, toàn màn hình; nút sửa nhanh, xin miễn tối ưu pin trực tiếp, mở màn tự khởi chạy ROM hãng và cài đặt ứng dụng.
- **WebView an toàn hơn:** chỉ cấp quyền micro/camera cho đúng origin máy chủ add-on; xử lý edge-to-edge/insets cho Android 15/16.
- **Giao diện tối ưu theo thiết bị:** sidebar dải icon ở màn 961–1260px; thẻ gọi gọn 2 cột trên điện thoại; chat full màn hình (ẩn topbar/bottom nav) khi mở hội thoại; Cài đặt chia cột cân bằng trên màn rộng; modal dạng tấm trượt từ đáy trên điện thoại; thanh nút cuộc gọi không rớt hàng ở màn 320px và gọn trên màn thấp/xoay ngang.
- Ký cùng upload key với 0.4.0, cài đè trực tiếp; `versionCode` 5, `versionName` 0.5.0.

### APK 0.4.0

- Thông báo **tin nhắn mới** (bấm mở đúng hội thoại) và **cuộc gọi nhỡ** (có nút **Gọi lại**) khi app đóng hoặc chạy nền.
- Tự bật lại trực tuyến nền sau khi khởi động lại máy hoặc cập nhật app (phụ thuộc giới hạn Android 15/ROM).
- Nút **Âm thanh** trong cuộc gọi chọn loa ngoài, ống nghe, tai nghe có dây, Bluetooth.
- Công tắc **Trực tuyến nền** để tắt kết nối nền khi muốn tiết kiệm pin; service nhả khoá khi app đang mở.
- Nút **Kiểm tra bản cập nhật** mở trang GitHub Releases.
- Mục **Thiết bị đang đăng nhập** trong Cài đặt để xem và thu hồi phiên từ xa; token nền mã hoá bằng Android Keystore.
- Ký bằng upload key phát hành mới thay cho debug key; cần gỡ APK 0.2.0 một lần khi nâng cấp.

### APK 0.2.0

- Thêm foreground service giữ WebSocket nền, thông báo thường trực và tự kết nối lại khi mạng chập chờn.
- Nhận cuộc gọi khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm; chuông và rung do service phát.
- Thông báo cuộc gọi đến có nút **Nghe máy**, **Trả lời video**, **Chỉ nghe**, **Từ chối**; bấm trả lời mở app và khôi phục cuộc gọi.
- Thêm mục trạng thái chạy nền và các nút **Quyền thông báo**, **Toàn màn hình**, **Tối ưu pin** trong Cài đặt.
- Gửi tín hiệu kết thúc cuộc gọi nếu WebView bị đóng giữa cuộc gọi; xoá token nền khi đăng xuất hoặc phiên hết hạn.
- Tương thích add-on Family VoIP 0.2.0 và 0.3.0.

### APK 0.1.0

- Bản đầu tiên: WebView native, tự dò máy chủ trong LAN, gọi thoại/video WebRTC, chat nhóm và chat riêng, quản lý thành viên, PIN, tự tối ưu băng thông và lọc ồn.
- Hỗ trợ gọi 4G qua STUN/TURN cùng add-on 0.2.0.

Xem chi tiết tại [CHANGELOG.md](CHANGELOG.md).
