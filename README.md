# Gọi Gia Đình - APK & hướng dẫn sử dụng

Ứng dụng Android chính thức cho **Family VoIP - Gọi Gia Đình**, tổng đài gọi thoại, gọi video và nhắn tin nội bộ gia đình tự host trên Home Assistant.

- **Tải APK mới nhất:** [family_voip-android-0.2.0.apk](apk/family_voip-android-0.2.0.apk)
- **Trang phát hành:** [GitHub Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases/latest)
- **Kiểm tra mã băm:** [SHA256SUMS](SHA256SUMS)
- **Lịch sử phiên bản:** [CHANGELOG.md](CHANGELOG.md)

Phiên bản APK hiện tại: **0.2.0** (versionCode 2, Android 7.0 trở lên). Add-on máy chủ khuyến nghị: **Family VoIP 0.3.0**.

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
- **Nhận cuộc gọi khi app không mở:** từ APK 0.2.0, foreground service giữ kết nối WebSocket riêng và hiện thông báo thường trực “Gọi Gia Đình đang trực tuyến”. Điện thoại vẫn nhận cuộc gọi khi app thu nhỏ, khoá màn hình hoặc bị vuốt khỏi đa nhiệm.
- **Trả lời từ màn hình khoá:** thông báo cuộc gọi đến có chuông, rung và nút **Nghe máy**, **Trả lời video**, **Chỉ nghe**, **Từ chối**. Bấm trả lời sẽ mở app và kết nối cuộc gọi; bấm từ chối xử lý ngay trên service.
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
| Máy chủ | Home Assistant chạy add-on **Family VoIP - Gọi nội bộ gia đình** 0.3.0 (khuyến nghị) |
| Kiến trúc Home Assistant | `amd64` hoặc `aarch64` |
| Mạng trong nhà | Điện thoại và Home Assistant cùng Wi-Fi/LAN, hoặc cùng mạng Tailscale/WireGuard |
| Gọi ngoài mạng/4G | Điện thoại truy cập được HTTPS của add-on qua Internet/VPN; cấu hình thêm TURN nếu mạng dùng CGNAT hoặc NAT đối xứng |
| Quyền trên điện thoại | Micro, camera, thông báo; nên tắt tối ưu pin cho app |

APK 0.2.0 vẫn dùng được với add-on 0.2.0 cũ, nhưng khi đó giao diện cũ chưa gọi service nền và app chỉ hoạt động như bản 0.1.0.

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

1. Tải file [family_voip-android-0.2.0.apk](apk/family_voip-android-0.2.0.apk) hoặc tải từ [GitHub Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases/latest).
2. Nếu muốn kiểm tra file tải về, so sánh mã SHA-256 với nội dung [SHA256SUMS](SHA256SUMS):

   ```text
   4ed81b58ed77e7671dfdcefc013ce9e6e829543a27ebd090d0a1aafefdd83a53  family_voip-android-0.2.0.apk
   ```

   Trên điện thoại có thể dùng app kiểm tra checksum, hoặc trên máy tính chạy `sha256sum family_voip-android-0.2.0.apk`.
3. Mở file APK trên điện thoại. Nếu Android hỏi, cho phép trình quản lý tệp/trình duyệt **cài đặt ứng dụng không xác định**.
4. Bấm **Cài đặt**. Nếu đã cài bản 0.1.0, bản 0.2.0 dùng cùng chữ ký nên cài đè trực tiếp, không mất dữ liệu app.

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

## 6. Bật quyền chạy nền và nhận cuộc gọi

APK 0.2.0 dùng foreground service với thông báo thường trực, wake lock và Wi-Fi lock. Service mở một WebSocket riêng tới add-on, đổ chuông cuộc gọi đến và phối hợp với WebView để kết nối cuộc gọi.

### Bắt buộc kiểm tra

1. **Quyền thông báo:** Android 13+ phải cho phép Thông báo. Vào **Cài đặt → Gọi trên điện thoại**; nếu thấy nút **Quyền thông báo**, bấm và bật quyền cho app.
2. **Tối ưu pin:** vào **Cài đặt → Gọi trên điện thoại → Tối ưu pin**, chọn **Không tối ưu hoá** (hoặc **Unrestricted**) cho Gọi Gia Đình. Một số hãng như Xiaomi, OPPO, vivo, Samsung còn có mục tự khởi chạy và khoá app gần đây; nên cho phép app chạy nền và khoá app trong đa nhiệm.
3. **Toàn màn hình (Android 14+):** nếu mục **Toàn màn hình** xuất hiện trong **Cài đặt → Gọi trên điện thoại**, bấm và bật quyền. Khi chưa bật, cuộc gọi vẫn đổ chuông và hiện thẻ thông báo đầu màn hình để trả lời, nhưng màn hình khoá có thể không tự sáng.
4. **Không chọn Force stop:** nếu bạn vào Cài đặt hệ thống và bấm **Force stop**, hoặc khởi động lại điện thoại, service sẽ dừng cho đến khi mở lại app. Vuốt app khỏi đa nhiệm thì service vẫn tiếp tục chạy.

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

### Gọi trên điện thoại

Hiển thị địa chỉ LAN, địa chỉ ngoài mạng (nếu add-on cấu hình `public_url`), trạng thái chạy nền, các nút **Quyền thông báo**, **Toàn màn hình**, **Tối ưu pin** khi có quyền chưa bật. Ngoài ra có **Đổi máy chủ** và **Tải lại app**.

### Về tổng đài này

Hiển thị phiên bản add-on, thành viên, thông tin bảo mật và nút **Đăng xuất**.

---

## 12. Cập nhật, đăng xuất và gỡ cài đặt

### Cập nhật APK

Tải APK mới trong [Releases](https://github.com/trankhanhduy2929-beep/family_voip_apk/releases) rồi cài đè. Các bản APK chính thức dùng cùng một khoá ký nên Android giữ nguyên dữ liệu app và phiên đăng nhập. Nếu Android báo xung đột chữ ký, bạn đang cài bản build từ khoá khác; hãy gỡ bản cũ trước.

Khi add-on được nâng cấp, mở lại app hoặc bấm **Tải lại app** để tải giao diện mới.

### Đăng xuất

Vào **Cài đặt → Về tổng đài này → Đăng xuất**. App gửi yêu cầu huỷ phiên tới add-on, xoá token khỏi thiết bị và tắt service nền. Dữ liệu gia đình trên Home Assistant vẫn giữ nguyên.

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
| App không đổ chuông khi đóng | Kiểm tra thông báo thường trực “Gọi Gia Đình đang trực tuyến” còn hiện; cấp quyền **Thông báo**; bấm **Tối ưu pin** để tắt tối ưu hoá; bật **Toàn màn hình** nếu có; không chọn Force stop. |
| Service nền tự tắt sau một lúc | Tắt tối ưu pin, cho phép tự khởi chạy và khoá app trong đa nhiệm (đặc biệt trên Xiaomi, OPPO, vivo, Samsung). |
| Không có chuông nhưng vẫn thấy cuộc gọi | Kiểm tra âm lượng chuông/thông báo, chế độ im lặng hoặc Không làm phiền của điện thoại. |
| Android 14 không tự sáng màn hình khoá | Vào **Cài đặt → Gọi trên điện thoại → Toàn màn hình** và bật quyền, hoặc mở khoá rồi trả lời từ thẻ thông báo. |
| Gọi 4G kẹt ở “Đang kết nối” | Kiểm tra điện thoại mở được HTTPS của add-on qua 4G; cấu hình TURN riêng hoặc Cloudflare TURN trong add-on; xem đường truyền trong bảng thông số cuộc gọi. |
| Không kết nối được cuộc gọi dù thấy online | Kiểm tra UDP giữa hai mạng, tắt AP isolation hoặc dùng TURN; thử gọi trong cùng Wi-Fi trước. |
| Trình duyệt LAN không có micro/camera | Dùng `https://<IP-HA>:8443` hoặc mở qua thanh bên Home Assistant. Trên trình duyệt, chạm nhẹ màn hình một lần nếu chưa nghe thấy tiếng do chính sách autoplay. |
| Không thấy nút tạo nhóm | Cần ít nhất một người thân khác trong nhà; nút **+** nằm ở đầu cột Tin nhắn. |
| Quên PIN | Nhờ quản trị gia đình khác đặt lại PIN trong **Người thân trong nhà**. |
| Cài APK báo chữ ký khác | Gỡ bản đang cài rồi cài lại APK chính thức từ repo này. |
| Đổi máy chủ xong không nhận cuộc gọi | Sau khi đổi máy chủ, đăng nhập lại để app bật service nền với địa chỉ mới. |

---

## 14. Bảo mật và quyền riêng tư

- **Dữ liệu tự host:** hồ sơ, nhóm, tin nhắn, ảnh và lịch sử cuộc gọi nằm trên add-on trong Home Assistant của bạn.
- **Media WebRTC:** tiếng và hình truyền trực tiếp P2P khi có thể; khi dùng TURN, gói đã mã hoá đi qua TURN và TURN không đọc được nội dung.
- **STUN công khai:** add-on dùng STUN của Google/Cloudflare để tìm địa chỉ công khai. Không có tài khoản hay dữ liệu gia đình nào gửi tới các máy chủ này.
- **PIN:** lưu dưới dạng băm PBKDF2-SHA256, không lưu PIN gốc.
- **Phiên đăng nhập:** trình duyệt/WebView lưu token trong localStorage; app Android lưu thêm token trong SharedPreferences riêng của app để service nền tự kết nối lại. Token không ghi ra log, bị xoá khi đăng xuất hoặc phiên hết hạn.
- **TLS:** app chấp nhận chứng chỉ tự ký của add-on cho đúng máy chủ đã cấu hình. Service nền chỉ kết nối tới đúng host đó.
- **Không quảng cáo, không analytics:** app không chứa SDK quảng cáo, không dùng Google Play Services.
- **Quyền ứng dụng:** micro và camera để gọi; thông báo để báo cuộc gọi; dịch vụ nền và tối ưu pin để giữ kết nối; toàn màn hình để mở cuộc gọi trên màn hình khoá; mạng và Wi-Fi để kết nối máy chủ.

---

## 15. Thông tin kỹ thuật

| Hạng mục | Giá trị |
| --- | --- |
| Tên ứng dụng | Gọi Gia Đình |
| Package | `vn.vndns.familyvoip` |
| Phiên bản APK | 0.2.0 (versionCode 2) |
| Android tối thiểu | 7.0 (API 24) |
| SDK biên dịch / đích | 36 |
| Kích thước APK | khoảng 89 KB |
| SHA-256 APK | `4ed81b58ed77e7671dfdcefc013ce9e6e829543a27ebd090d0a1aafefdd83a53` |
| Khoá ký | `CN=Family VoIP Debug, O=FamilyVoip, C=VN` (cố định cho các bản cập nhật) |
| Add-on đi kèm | Family VoIP 0.3.0 cho Home Assistant (`amd64`, `aarch64`) |
| Giao thức tín hiệu | HTTPS/WSS tới add-on, WebSocket `/ws?device=android-bg` cho service nền |

### Quyền Android được khai báo

- `INTERNET`, `ACCESS_NETWORK_STATE`, `ACCESS_WIFI_STATE`: kết nối máy chủ và giữ Wi-Fi khi chạy nền.
- `CAMERA`, `RECORD_AUDIO`, `MODIFY_AUDIO_SETTINGS`: gọi video, gọi thoại và định tuyến âm thanh.
- `VIBRATE`: rung khi có cuộc gọi đến.
- `WAKE_LOCK`: giữ CPU tỉnh để service nền không bỏ lỡ cuộc gọi.
- `POST_NOTIFICATIONS`: hiện thông báo trực tuyến và cuộc gọi đến trên Android 13+.
- `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_SPECIAL_USE`: chạy service nền giữ kết nối nhận cuộc gọi.
- `USE_FULL_SCREEN_INTENT`: mở màn hình cuộc gọi trên màn hình khoá khi hệ thống cho phép.
- `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`: mở hộp thoại xin miễn tối ưu pin.

---

## 16. Lịch sử phiên bản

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
