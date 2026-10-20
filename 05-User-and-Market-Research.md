# 5. User and Market Research

## 1. Số liệu khảo sát thực tế (N=8)
* **100%** người khảo sát từng sử dụng công nghệ để điểm danh trong học kỳ qua.
* **100%** đối tượng tham gia là sinh viên (người thực hiện điểm danh), chưa có mẫu đại diện giảng viên trực tiếp quản lý phiên.

### Các sự cố thường gặp nhất trong phòng học:
* **50.0% (4/8):** Mạng 4G/Wi-Fi yếu, không quét được hoặc không gửi được dữ liệu.
* **50.0% (4/8):** Mã QR đổi quá nhanh hoặc màn hình máy chiếu bị lóa khiến camera khó nhận diện.
* **37.5% (3/8):** Định vị GPS báo sai vị trí do phòng học kín hoặc ở tầng cao.
* **12.5% (1/8):** Thao tác quá nhiều bước gây ùn tắc tại cửa lớp.

### Hành vi xử lý khi gặp sự cố kỹ thuật:
* **87.5%** sinh viên tạo thêm việc phát sinh cho giảng viên: **62.5%** báo ngay lập tức để điểm danh bù và **25.0%** đợi hết giờ để giải quyết.
* **12.5%** nhờ bạn chụp ảnh chứng minh hộ.
* **0%** chấp nhận bỏ qua buổi học.

### Mức độ đón nhận tính năng & bảo mật:
* **75.0%** rất hài lòng khi hệ thống chỉ ghi nhận trạng thái *Inside geofence* thay vì theo dõi tọa độ GPS chi tiết.
* **75.0%** đồng tình với cơ chế cảnh báo pin yếu/mất kết nối (*Heartbeat*) để bảo vệ quyền lợi sinh viên.
* **75.0%** ủng hộ việc phát hiện thiết bị Root/Jailbreak hoặc di chuyển bất thường (*Impossible Travel*).
* **50.0%** hoàn toàn ủng hộ xác thực khuôn mặt/vân tay cục bộ; **25.0%** e ngại về quyền riêng tư và **12.5%** sợ phiền phức.
* **87.5%** chấp nhận bật Bluetooth/Wi-Fi để hỗ trợ quét vị trí trong nhà (trong đó **37.5%** chỉ bật tạm thời lúc điểm danh rồi tắt ngay).

## 2. Giải thích số liệu & Insight cho QuickAttend
* **Hạ tầng lớp học là điểm nghẽn lớn nhất:** Tỷ lệ lỗi mạng (50%) và QR khó quét (50%) cho thấy hệ thống không thể phụ thuộc hoàn toàn vào đường truyền ổn định. QuickAttend cần cơ chế hàng đợi ngoại tuyến (*Offline Queue*) và tối ưu độ tương phản của Dynamic QR.
* **Điểm danh lỗi làm gián đoạn việc giảng dạy:** Việc 87.5% sinh viên phải gặp giảng viên để xử lý thủ công gây tốn thời gian tiết học. Tính năng gửi Heartbeat/Pin yếu tự động (được 75% ủng hộ) sẽ giúp giảng viên duyệt bù chỉ với 1 chạm.
* **Nguy cơ quá tải thao tác (UX Bottleneck):** Phản hồi mở chỉ ra việc gộp đồng thời QR + GPS dễ làm chậm tốc độ điểm danh nếu mạng chập chờn hoặc máy cũ không hỗ trợ. QuickAttend bắt buộc phải có cơ chế Fallback (dự phòng) linh hoạt thay vì bắt người dùng làm lại từ đầu.
* **Minh bạch dữ liệu giúp tăng tỷ lệ chấp nhận:** Người dùng ủng hộ mạnh mẽ việc bảo mật quyền riêng tư (75% ủng hộ cơ chế chỉ lưu trạng thái Geofence). Điều này chứng minh định hướng thiết kế bảo mật nhẹ nhàng của ứng dụng là đúng đắn.