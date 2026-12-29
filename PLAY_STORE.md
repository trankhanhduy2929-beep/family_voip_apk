# Google Play — Hồ sơ & hướng dẫn phát hành A–Z

Tài liệu này gom đủ nội dung để đưa **Gọi Gia Đình (Family VoIP)** lên Google Play: bản phát hành, store listing, ảnh, khai báo App content, hướng dẫn upload và các lỗi thường gặp. Anh chỉ cần làm theo thứ tự, phần nào có chữ **copy** thì dán nguyên vào Play Console.

## 0. Bản phát hành hiện tại

| Hạng mục | Giá trị |
| --- | --- |
| Tên app | Gọi Gia Đình — Family VoIP |
| Package | `vn.vndns.familyvoip` |
| Phiên bản | `0.5.3` (`versionCode 8`) |
| AAB để upload Play | `dist/family_voip-0.5.3-release.aab` (486.812 bytes) — SHA-256 `2cdfc0f74649dbfec1f3cb108d79c71a49aae722d689fe3ce5502bb1af349535` |
| APK sideload | `dist/family_voip-android-0.5.3-release.apk` (491.056 bytes) — SHA-256 `238bfb51e78261ff6e1ad28ae21a57b4aafb76071389379f6127caf761d1199f` |
| Chữ ký upload key | `CN=Family VoIP, O=Family VoIP, C=VN`, SHA-256 `95:1C:D5:EB:D4:1F:D6:C2:E7:46:F7:0C:10:8A:92:D7:1B:20:28:F3:DB:27:8E:25:4E:30:75:BA:FA:98:90:33` |
| SDK Android | `0.5.1` |
| Add-on Family VoIP | `0.5.3` (bump đồng bộ; không đổi máy chủ) |
| GitHub Release | https://github.com/trankhanhduy2929-beep/family_voip_apk/releases/tag/v0.5.3 (có APK, AAB, SHA256SUMS) |
| Chính sách quyền riêng tư | https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html |
| Trang hỗ trợ (website) | https://trankhanhduy2929-beep.github.io/family_voip_apk/ |
| Báo lỗi / liên hệ | https://github.com/trankhanhduy2929-beep/family_voip_apk/issues |
| Ảnh store | Thư mục `store/` trên GitHub (và trong repo local) |

Chưa có sẵn trong repo: **email hỗ trợ** và **video demo FGS** (bắt buộc quay trên máy Android thật khi khai báo FGS `microphone`/`camera`). Anh tự điền email vào mục Developer profile/Store listing; video quay theo mục 6.

## 1. Play Console trước khi tạo app

1. **Tài khoản Google Play Console**: https://play.google.com/console — phí đăng ký một lần **25 USD**. Cần xác minh danh tính (giấy tờ tuỳ thân; tổ chức cần mã D-U-N-S). Thông tin nhà phát triển (tên, địa chỉ, email) sẽ công khai trên Play.
2. **Loại tài khoản**:
   - **Tài khoản cá nhân** tạo mới sau 13/11/2023 phải chạy **closed testing với ít nhất 12 tester** đã opt-in, **liên tục 14 ngày**, rồi mới xin quyền **Production access**. Play Console sẽ hiện mục này; nếu chưa thấy nghĩa là tài khoản không thuộc diện bị áp dụng hoặc anh đã đáp ứng.
   - **Tài khoản tổ chức** không cần 12 tester/14 ngày nhưng cần mã D-U-N-S khi xác minh.
3. Bật **2-Step Verification** cho tài khoản Google. Không gửi mật khẩu/2FA qua chat cho bất kỳ ai.
4. Chuẩn bị **email hỗ trợ** (sẽ hiện công khai trong Store listing), ví dụ email cá nhân/công ty của anh. Không dùng email nhận mã bí mật.
5. Giữ file `android/keystore/family_voip_upload.jks` + `keystore.properties` ở nơi an toàn (đã ignore, không commit). Mất upload key = không cập nhật được app (trừ khi dùng Play App Signing recovery).

## 2. Tạo app trong Play Console

1. **All apps → Create app**.
2. **App name**: `Gọi Gia Đình - Family VoIP` (kiểm tra giới hạn 30 ký tự trên form).
3. **Default language**: `Vietnamese (vi-VN)`.
4. **App or game**: `App`.
5. **Free or paid**: `Free`.
6. Tích 2 ô xác nhận (Developer Program Policies, US export laws) → **Create app**.
7. Vào **Dashboard → App integrity / Play App Signing**: chọn **Play App Signing** (Google giữ app signing key, anh giữ upload key). AAB 0.5.3 đã ký đúng upload key nên upload được ngay.
8. Nếu app đã tạo trước đây, kiểm tra **Package name** phải là `vn.vndns.familyvoip` (không đổi được sau khi upload AAB).

## 3. Store listing (copy-paste)

Vào **Grow → Store presence → Main store listing**. Ngôn ngữ mặc định `vi-VN`.

### Tên ứng dụng (App name, tối đa 30 ký tự)

```text
Gọi Gia Đình - Family VoIP
```

### Mô tả ngắn (Short description, tối đa 80 ký tự)

```text
Tổng đài gọi video, nhắn tin riêng cho gia đình, tự host trên Home Assistant.
```

### Mô tả đầy đủ (Full description, tối đa 4000 ký tự)

```text
Gọi Gia Đình biến Home Assistant của bạn thành tổng đài riêng cho cả nhà: gọi thoại, gọi video và nhắn tin nội bộ. Dữ liệu nằm trên máy chủ của bạn, không quảng cáo, không theo dõi.

ỨNG DỤNG HOẠT ĐỘNG CÙNG ADD-ON FAMILY VOIP
Để gọi và nhắn tin thật, cài add-on miễn phí Family VoIP trên Home Assistant, rồi kết nối app tới địa chỉ HTTPS của add-on (trong LAN hoặc qua tên miền riêng). Không cần số điện thoại, không cần tài khoản mạng xã hội.

TÍNH NĂNG CHÍNH
• Gọi thoại và gọi video: ưu tiên đường truyền trực tiếp P2P trong LAN, tự dùng STUN/TURN khi gọi qua 4G.
• Nhắn tin: chat cả nhà, chat riêng từng người, tạo nhóm trò chuyện, gửi ảnh.
• Nhận cuộc gọi đến, tin nhắn mới và cuộc gọi nhỡ khi app thu nhỏ hoặc khoá màn hình; trả lời hoặc từ chối ngay từ thông báo.
• Lọc ồn, chống vọng và tự tối ưu băng thông theo chất lượng mạng.
• Chọn loa ngoài, ống nghe, tai nghe có dây hoặc Bluetooth trong cuộc gọi.
• Hồ sơ riêng cho từng thành viên với avatar, màu và PIN; quản lý thiết bị đang đăng nhập.
• Kết nối nhanh trong LAN hoặc bằng tên miền riêng.

DÙNG THỬ BẢN DEMO
Chưa có máy chủ? Mở app và bấm "Dùng thử bản demo (không cần máy chủ)" để xem toàn bộ giao diện với dữ liệu mẫu: gọi thoại/video mô phỏng, chat có trả lời tự động, cài đặt. Bản demo chạy trên máy, không dùng micro/camera thật và không cần mạng.

QUYỀN RIÊNG TƯ
• Không quảng cáo, không analytics, không SDK theo dõi.
• Tin nhắn, ảnh và lịch sử cuộc gọi nằm trên máy chủ Home Assistant của bạn; nhà phát triển không truy cập được.
• Cuộc gọi WebRTC được mã hoá giữa hai thiết bị.
• Chính sách quyền riêng tư: https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html

LƯU Ý
• Cần add-on Family VoIP trên Home Assistant để gọi và nhắn tin thật.
• Ứng dụng không dùng cho cuộc gọi khẩn cấp (112/113/114/115) và không phải dịch vụ điện thoại công cộng.
• Hướng dẫn cài đặt: https://github.com/trankhanhduy2929-beep/my_hass_addon_public/tree/main/family_voip
```

### Ảnh và biểu tượng (tải từ thư mục `store/`)

| Mục trong Play Console | File | Kích thước / yêu cầu |
| --- | --- | --- |
| App icon | `store/icon-512.png` | 512×512 PNG, đúng chuẩn Play |
| Feature graphic | `store/feature-graphic-1024x500.png` | 1024×500 PNG |
| Phone screenshots (tối đa 8, tối thiểu 2) | `store/phone-1-home.png`, `phone-2-chat.png`, `phone-3-call.png`, `phone-4-incoming.png`, `phone-5-settings.png` | 1080×1920 (9:16) PNG, thứ tự này nên đặt trước |
| Tablet screenshots | `store/tablet-1-home-landscape.png`, `tablet-2-chat-landscape.png`, `tablet-4-call-landscape.png` (2560×1600), `tablet-3-home-portrait.png` (1600×2560) | Dùng cho mục **7-inch / 10-inch tablet** nếu Play Console yêu cầu |

Các ảnh trên chụp từ giao diện thật của app 0.5.3 (dữ liệu mẫu trong chế độ demo, đã ẩn thanh DEMO để ảnh store sạch; không vẽ lại giao diện). Nếu anh muốn ảnh có thanh DEMO, chụp lại từ app trên máy thật.

### Chi tiết bổ sung

- **App category**: `Communication` (phù hợp nhất; nếu không có chọn `Tools`).
- **Tags**: chọn `Communication`, `Productivity`, `Utilities` hoặc các tag gần nhất Play gợi ý.
- **Contact details → Email**: điền email hỗ trợ của anh (bắt buộc, hiện công khai).
- **Website**: `https://trankhanhduy2929-beep.github.io/family_voip_apk/`
- **Privacy policy**: `https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html`

### Bản tiếng Anh (tuỳ chọn — nếu thêm ngôn ngữ English)

```text
App name: Family VoIP - Goi Gia Dinh
Short description: Private family video calls and chat, self-hosted on Home Assistant.
Full description: Family VoIP turns your own Home Assistant add-on into a private family intercom with video calls, voice calls, group chat and photo sharing. Messages and call history stay on your server; there are no ads, analytics or tracking SDKs. Reviewers can try the full interface without a server: open the app and tap "Dùng thử bản demo (không cần máy chủ)" on the first screen. Demo mode runs locally with sample data and uses no network, microphone or camera. Full use requires the Family VoIP add-on on your own Home Assistant.
```

## 4. App content — trả lời từng mục

Vào **Policy → App content** trong Play Console.

### 4.1. Privacy policy

- URL: `https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html`
- Kiểm tra bằng cửa sổ ẩn danh trước khi lưu; trang đã dựng sẵn trên GitHub Pages, tiếng Việt + English, ngày cập nhật 29/12/2026.

### 4.2. App access (bắt buộc)

Chọn **All functionality in my app is not restricted**? **Không** — bản thật cần máy chủ. Chọn **All or some functionality is restricted** rồi dán hướng dẫn sau vào ô **Instructions**:

```text
This app is the Android client for Family VoIP, a self-hosted family intercom that each family runs on its own Home Assistant add-on. Production use requires the user's own server, so no shared production account exists.

Reviewers can test the full app interface without a server or credentials:
1. Open the app.
2. On the first screen, tap "Dùng thử bản demo (không cần máy chủ)" (Try the demo, no server required).
3. The app opens the real interface with local sample data: 5 family members, group and direct chats, call history, simulated audio/video calls, profiles and settings. A DEMO bar stays at the top; "Gọi đến thử" simulates an incoming call and "Thoát demo" returns to the server setup screen.

Demo mode runs entirely on the device: no network requests, no real microphone/camera, no foreground service and no Android permissions. No login, server address, PIN or demo account is needed.
```

### 4.3. Ads

- **Does your app contain ads?** → **No**.
- **Contains in-app purchases?** → **No** (nếu Play hỏi ở mục khác).

### 4.4. Content rating (IARC)

Chọn **Start questionnaire** → Category: **Communication** (hoặc Utility/Productivity nếu form không có Communication). Trả lời trung thực theo gợi ý:

| Câu hỏi nhóm | Gợi ý trả lời |
| --- | --- |
| Bạo lực, máu me, kinh dị | Không |
| Nội dung tình dục / khoả thân | Không |
| Ngôn từ thô tục | Không (người dùng tự nhắn cho nhau trên server riêng; app không có nội dung mẫu xấu) |
| Rượu, thuốc lá, ma tuý | Không |
| Cờ bạc, cá cược | Không |
| Chia sẻ vị trí | Không |
| Người dùng tương tác / chia sẻ nội dung (chat, ảnh, gọi video) | **Có** — chỉ giữa các thành viên do quản trị gia đình tự thêm trên máy chủ của họ; không có cộng đồng công khai, không tìm kiếm người lạ, không quảng cáo |
| Nội dung do người dùng tạo được kiểm duyệt? | Quản trị gia đình kiểm soát thành viên và có thể xoá thành viên/nhóm; máy chủ thuộc quyền quản trị của gia đình, không có báo cáo công khai |
| Mua sắm, cờ bạc, trò chuyện với người lạ | Không |

Play Console sẽ hiện xếp hạng dự kiến (thường **Everyone / 3+** hoặc **Teen** do có giao tiếp người dùng); cứ gửi theo kết quả IARC. Không tự chọn tuổi thấp hơn kết quả.

### 4.5. Target audience and content

- **Target age groups**: chọn **13+** (hoặc **18+** nếu muốn tránh hoàn toàn chính sách trẻ em và Families). Không chọn nhóm dưới 13.
- **Is your app designed for families?** → **No**.
- Nếu chọn nhóm dưới 13 sẽ phải tuân thủ Families Policy (không cần thiết cho app này).

### 4.6. Data safety (gợi ý khai báo thận trọng)

Nhà phát triển không vận hành máy chủ và không nhận dữ liệu. Tuy nhiên app **gửi dữ liệu ra khỏi thiết bị tới máy chủ do người dùng tự host**, nên khai báo thận trọng như sau (đối chiếu câu hỏi thực tế trên form Play Console):

1. **Does your app collect or share any of the required user data types?** → **Yes**.
2. Các loại dữ liệu:
   | Data type | Collected | Shared | Mục đích | Ghi chú |
   | --- | --- | --- | --- | --- |
   | Personal info → Name | Yes (bắt buộc) | No | App functionality | Tên hồ sơ gia đình |
   | Personal info → Other info | Yes (tuỳ chọn) | No | App functionality | Vai trò trong nhà |
   | Messages → In-app messages | Yes (tuỳ chọn) | No | App functionality | Chat gia đình/nhóm |
   | Photos and videos → Photos | Yes (tuỳ chọn) | No | App functionality | Ảnh gửi chat hoặc avatar do người dùng chọn |
   | Audio → Voice or sound recordings | Yes (tuỳ chọn) | No | App functionality | Truyền trong cuộc gọi; không ghi âm/lưu bản ghi |
   | App activity → App interactions | Yes (tuỳ chọn) | No | App functionality | Lịch sử cuộc gọi (thời gian, loại, trạng thái, thời lượng) |
3. **Is all of the user data collected by your app encrypted in transit?** → **Yes** (HTTPS/WSS, WebRTC DTLS-SRTP).
4. **Do you provide a way for users to request that their data is deleted?** → **Yes**. Ghi chú: người dùng đăng xuất/gỡ cài đặt để xoá dữ liệu cục bộ; quản trị gia đình xoá dữ liệu trên máy chủ tự host. Có thể điền URL chính sách riêng tư.
5. **Is any of the data collected and shared with third parties?** → **No** (nhà phát triển không chia sẻ; máy chủ là của người dùng; TURN nếu có chỉ chuyển tiếp gói đã mã hoá do người dùng cấu hình).
6. **Data processed ephemerally?** Với dữ liệu âm thanh cuộc gọi: chọn **Có** (không lưu bản ghi). Nếu form hỏi riêng từng loại, áp dụng cho Audio.
7. Không chọn: Location, Contacts, Calendar, Email, Phone number, Financial, Health, Web browsing, Device IDs, Crash logs, Diagnostics (app không dùng).
8. Security practices: **Independent security review** → No; **Data encrypted in transit** → Yes; **Users can request data deletion** → Yes.
9. Ghi chú trong **Review notes** (mục 7 bên dưới): app là client tự host, dữ liệu chỉ đi tới máy chủ của người dùng, nhà phát triển không có quyền truy cập.

> Nếu Play Console có ô giải thích thêm hoặc reviewer hỏi lại, trả lời đúng thực tế trên. Không khai "không thu thập dữ liệu" nếu app truyền dữ liệu ra máy chủ (dù máy chủ là của người dùng), vì có thể bị coi là khai báo không khớp.

### 4.7. Foreground service (FGS) — khai báo bắt buộc

Manifest đã khai báo `specialUse|microphone|camera`. Trong **App content → Foreground service** (hoặc khi Play Console hỏi trong lúc review), khai báo đủ 3 loại và lý do:

```text
App: Gọi Gia Đình (Family VoIP) - vn.vndns.familyvoip

1) specialUse
The app can keep a persistent foreground service ("Gọi Gia Đình đang trực tuyến") that holds an authenticated WebSocket connection to the user's own self-hosted Family VoIP add-on, so the user receives incoming calls, new chat messages and missed-call notifications while the app is in the background, screen is locked or the app was swiped away. The service is optional: the user can turn "Trực tuyến nền" (background online) off in Settings. A persistent notification is always shown.

2) microphone
Used only during an active call. When a call starts while the app is visible, the foreground service raises its type to include microphone so Android 11+ does not cut the microphone when the user locks the screen or switches apps. When the call ends, the service lowers back to specialUse. If RECORD_AUDIO is missing, the app falls back to specialUse without crashing.

3) camera
Used only during a video call. The foreground service includes camera type only while a video call is active and CAMERA permission is granted; it lowers back to specialUse when the call ends.
```

- **Video demo FGS**: Play Console yêu cầu link video (YouTube unlisted/Google Drive có quyền xem) quay trên **máy Android thật**, không phải bản demo mô phỏng. Kịch bản quay 40–70 giây:
  1. Mở app thật, kết nối add-on Family VoIP trên HA (LAN hoặc tên miền), đăng nhập.
  2. Bắt đầu gọi thoại tới một thành viên khác (hoặc dùng điện thoại thứ hai nhận cuộc gọi) → bấm Home hoặc khoá màn hình vài giây → mở lại app → micro vẫn hoạt động/cuộc gọi tiếp tục.
  3. Bắt đầu gọi video → thấy camera/micro vẫn chạy khi chuyển app hoặc khoá màn hình.
  4. Kết thúc cuộc gọi → thông báo thường trực trở lại "Gọi Gia Đình đang trực tuyến".
  5. Đưa điện thoại vào nền, nhắn tin từ thiết bị khác để thấy thông báo tin nhắn mới.
  6. Mở **Cài đặt → Gọi trên điện thoại**, chỉ vào bảng **Chạy nền & quyền micro** và công tắc **Trực tuyến nền**.

### 4.8. Battery optimization (`REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`)

Play Console sẽ hỏi vì sao cần quyền này. Dán đoạn sau (giải thích bằng tiếng Anh):

```text
Family VoIP is a self-hosted family intercom. Users rely on the app to receive incoming calls, new chat messages and missed-call notifications while the screen is locked or another app is open. When "Background online" is enabled, the app runs a user-visible foreground service with a persistent notification and holds a WebSocket connection to the user's own Home Assistant add-on. Some Android devices suspend background network connections under battery optimization, which causes missed calls. The app opens the battery optimization exemption dialog only after the user taps "Tắt tối ưu pin" in Settings -> Call on phone and sees an explanation; the user can decline. Every feature, including calls and chat, still works while the app is open without this permission. The permission is not required and no foreground service is started in demo mode.
```

### 4.9. Các mục khác trong App content

- **Photo and video permissions**: app không xin `READ_MEDIA_IMAGES`/`READ_MEDIA_VIDEO`; ảnh do người dùng chọn qua bộ chọn ảnh hệ thống (SAF). Nếu form hỏi, chọn **Không cần**.
- **Government apps**: No. **Financial features**: No. **Health**: No. **News**: No. **COVID-19**: No.
- **VPN**: No (không phải app VPN).
- **Data deletion**: app không có tài khoản do nhà phát triển quản lý; nếu form hỏi URL xoá tài khoản, giải thích trong review notes rằng dữ liệu do người dùng tự host và xoá trong app/quản trị máy chủ. Có thể trỏ tới `https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html`.

## 5. Upload AAB và test nội bộ

1. Play Console → app → **Testing → Internal testing → Create new release** (hoặc **Releases → Testing** tuỳ giao diện hiện tại).
2. Kéo file `dist/family_voip-0.5.3-release.aab` vào mục **App bundle** (hoặc **Upload**).
3. **Release name**: `0.5.3 (8) - demo cho reviewer`.
4. **Release notes** (dán):

```text
<vi-VN>
- Thêm chế độ demo cho người đánh giá: bấm "Dùng thử bản demo (không cần máy chủ)" ở màn hình đầu để xem giao diện, gọi thoại/video mô phỏng và chat mẫu; không cần máy chủ, mạng, micro/camera thật.
- Sửa hiển thị màn hình đen trên tablet Android 16, tối ưu giao diện theo thiết bị.
- Cài đè trực tiếp từ 0.4.0/0.5.0/0.5.1/0.5.2; dữ liệu giữ nguyên.
</vi-VN>
<en-US>
- Added a demo mode for reviewers: tap "Dùng thử bản demo (không cần máy chủ)" on the first screen to explore the UI, simulated voice/video calls and sample chat; no server, network, microphone or camera required.
- Fixed black screen on Android 16 tablets and improved responsive layout.
- Direct upgrade from 0.4.0/0.5.0/0.5.1/0.5.2; data is preserved.
</en-US>
```

5. Bấm **Next → Save → Review release → Start rollout to Internal testing**. Nếu Play Console báo thiếu App content, quay lại mục 4.
6. **Testers**: tạo email list (dùng email của anh + người nhà), thêm vào Internal testing; copy **opt-in URL** gửi cho tester; họ mở link, đồng ý làm tester, cài app từ Play Store.
7. Cài thử từ Play Store trên một máy Android thật: mở màn hình đầu → bấm **Dùng thử bản demo** → thử chat, gọi, **Gọi đến thử**, **Thoát demo**. Kiểm tra bản thật bằng cách kết nối add-on của anh.

## 6. Closed testing 12 tester / 14 ngày (nếu tài khoản cá nhân yêu cầu)

1. **Testing → Closed testing → Create track** (hoặc dùng track có sẵn), tạo release từ AAB `0.5.3`.
2. Thêm **tối thiểu 12 tester** (email Google thật, khác nhau; có thể dùng email người thân/bạn bè). Gửi opt-in link cho từng người.
3. Yêu cầu tester: nhận lời mời, cài app từ Play Store (link opt-in), mở app ít nhất một lần và **giữ cài đặt liên tục 14 ngày**. Play Console đếm số tester đã opt-in và cài đặt; 14 ngày tính liên tục, không được rút tester giữa chừng.
4. Sau 14 ngày, vào **Dashboard → Production access → Apply for production access**, trả lời các câu hỏi về quá trình test và gửi. Có thể mất vài ngày để Google duyệt.
5. Nếu tài khoản không bị yêu cầu, bỏ qua bước này và lên Production trực tiếp.

## 7. Review notes cho Google Play

Trong **Publishing overview / Review notes** (hoặc ghi chú gửi reviewer), dán:

```text
App access: open the app, tap "Dùng thử bản demo (không cần máy chủ)" on the first screen. The demo runs fully offline with sample data and requires no account, server or permissions.

About the app: Gọi Gia Đình is an Android client for Family VoIP, a self-hosted family intercom that runs on the user's own Home Assistant add-on. Real calls and chats connect only to the server address the user enters. The developer does not operate a central server and does not receive user data.

Demo mode: no network requests, no real microphone or camera, no foreground service and no runtime permissions. It includes sample chats, simulated audio/video calls and an incoming-call simulation. The DEMO bar at the top has "Gọi đến thử" (simulate incoming call) and "Thoát demo" (exit).

Foreground service: the real app (not demo) uses a persistent foreground service for optional background online, with type specialUse, and temporarily adds microphone/camera only during a call. The permission explanation and FGS video are submitted with the app content declarations.
```

## 8. Phát hành Production

1. Sau khi Internal testing ổn (và đã qua Closed testing 14 ngày nếu bị yêu cầu): **Testing → Internal testing → Promote release → Production** hoặc **Production → Create new release** → chọn AAB `0.5.3` đã upload.
2. **Countries/regions**: chọn tất cả quốc gia (hoặc Việt Nam trước nếu muốn thử).
3. **Rollout**: chọn `100%` nếu tự tin, hoặc staged rollout 20% → 50% → 100%.
4. Kiểm tra lại danh sách **App content** không còn mục đỏ (Privacy policy, App access, Ads, Content rating, Target audience, Data safety, FGS, Battery optimization).
5. Bấm **Send for review**. Thời gian duyệt lần đầu thường vài ngày đến hơn 1 tuần. Theo dõi email Play Console và mục **Policy → App status**.
6. Nếu bị từ chối: đọc kỹ lý do trong Play Console, sửa đúng mục tương ứng, trả lời trong **Appeal** nếu cần. Lỗi thường gặp và cách sửa ở mục 9.

## 9. Lỗi thường gặp với app dạng này và cách sửa

| Lỗi / câu hỏi của reviewer | Cách xử lý |
| --- | --- |
| "App requires login/server, we cannot review" | Đã có demo; kiểm tra App access trỏ đúng hướng dẫn bấm **Dùng thử bản demo**; thử cài từ Internal testing trên máy mới để chắc nút demo hiện ngay màn hình đầu. |
| "Foreground service declaration required / video missing" | Khai báo đủ `specialUse`, `microphone`, `camera`; đính kèm video quay trên máy thật (mục 4.7). Demo không bật FGS nên không dùng video demo thay được. |
| "Battery optimization permission is not core functionality" | Dán giải thích mục 4.8, nhấn mạnh người dùng tự bật trong Cài đặt, có thể từ chối, không bắt buộc để dùng app. |
| "Data safety mismatch" | Đối chiếu mục 4.6 với chính sách quyền riêng tư; nhớ khai báo dữ liệu rời thiết bị tới máy chủ tự host. |
| "Privacy policy URL unreachable" | Mở thử `https://trankhanhduy2929-beep.github.io/family_voip_apk/privacy.html` ở cửa sổ ẩn danh; đảm bảo repo public và GitHub Pages đang bật ở `/docs`. |
| "Screenshots don't match app" | Ảnh store chụp từ giao diện thật 0.5.3 (demo); nếu cần chụp lại từ app thật, dùng điện thoại/tablet thật rồi thay ảnh trong `store/`. |
| "Target API level too low" | AAB đang `targetSdk 36`; nếu Play nâng yêu cầu, tăng `targetSdk` trong `android/app/build.gradle.kts` rồi build lại. |
| "Account deletion required" | App không có tài khoản do nhà phát triển quản lý; giải thích trong review notes và trỏ chính sách quyền riêng tư. |
| App bị từ chối vì nội dung/UGC | Giải thích đây là app gia đình tự host, không có cộng đồng công khai; quản trị gia đình tự thêm/thành viên và xoá nội dung trên máy chủ của họ. |

## 10. Sau khi phát hành & các bản cập nhật

- Mỗi lần sửa app: tăng `versionCode` (+1) và `versionName` trong `android/app/build.gradle.kts`, cập nhật `CHANGELOG.md`, build lại AAB/APK, ký cùng upload key, upload AAB mới vào Play Console. Không sửa tag/release cũ; tạo release GitHub mới.
- Giữ file upload keystore + mật khẩu an toàn; không gửi qua chat, không commit.
- Khi đổi quyền/FGS/dữ liệu: cập nhật lại App content (Data safety, FGS, privacy policy) trước khi gửi review.
- Quy trình build lại:

```bash
cd /opt/apk-lab/input/family_voip/android
GRADLE_USER_HOME=/opt/apk-lab/tools/gradle-user ANDROID_HOME=/opt/apk-lab/tools/android/sdk \
  /tmp/opencode/gradle/gradle-8.14.3/bin/gradle --no-daemon \
  :familyvoip-client:assembleRelease :app:bundleRelease :app:assembleRelease
# AAB: app/build/outputs/bundle/release/app-release.aab
```

## 11. Checklist trước khi bấm Submit

- [ ] Đã tạo Play Console + xác minh danh tính + thanh toán (nếu tài khoản mới).
- [ ] Đã điền email hỗ trợ, website, privacy policy URL (kiểm tra bằng tab ẩn danh).
- [ ] Đã upload icon 512×512, feature graphic 1024×500, ít nhất 2 ảnh điện thoại (+ ảnh tablet nếu có).
- [ ] Đã điền tên, mô tả ngắn, mô tả đầy đủ, phân loại, tags.
- [ ] Đã hoàn tất App access, Ads (No), Content rating, Target audience, Data safety.
- [ ] Đã khai báo FGS `specialUse`, `microphone`, `camera` + video quay trên máy thật.
- [ ] Đã điền giải thích `REQUEST_IGNORE_BATTERY_OPTIMIZATIONS`.
- [ ] Đã upload AAB `dist/family_voip-0.5.3-release.aab` vào Internal testing, cài thử từ Play Store, bấm demo và kiểm tra **Gọi đến thử** / **Thoát demo**.
- [ ] Đã gửi tester (12 người/14 ngày nếu tài khoản cá nhân yêu cầu), rồi xin Production access.
- [ ] Đã bấm **Send for review** và theo dõi email Play Console.

## 12. Ghi chú kỹ thuật cho người phát hành

- App 0.5.3 dùng SDK Android 0.5.1; add-on Family VoIP 0.5.3 (bump đồng bộ, không đổi API/máy chủ so với 0.5.2).
- Build bằng Gradle 8.14.3 + AGP 8.13.2, `minSdk 24`, `compileSdk`/`targetSdk 36`.
- Kiểm tra chất lượng: 35 test backend pass, ruff sạch; test demo Playwright đầy đủ; APK/AAB đúng upload key, `bundletool validate` VALID; chưa chạy trên thiết bị Android thật trong lab (cần anh cài thử từ Internal testing).
- Chính sách quyền riêng tư nằm ở `PRIVACY.md` + `docs/privacy.html` (đã bật GitHub Pages từ nhánh `main`, thư mục `/docs`); trang hỗ trợ ở `docs/index.html`.
- Ảnh store nằm trong `store/`, chụp từ giao diện thật của app 0.5.3 (dữ liệu mẫu của bản demo, đã ẩn thanh DEMO; không vẽ lại giao diện).
