# Lịch sử phiên bản APK Gọi Gia Đình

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
