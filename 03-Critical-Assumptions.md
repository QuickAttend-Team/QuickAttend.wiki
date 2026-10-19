# 3. Critical Assumptions

Để phát triển giải pháp QuickAttend đúng hướng, nhóm xác định các giả định quan trọng nhất (Critical Assumptions) trên 3 khía cạnh: Nhu cầu/Hành vi người dùng, Khả năng kỹ thuật/Bảo mật, và Khả năng vận hành/Chuyển giao[cite: 13].

## Liệt kê các giả định quan trọng

### Về Giảng viên & Trợ giảng (Người điều hành)
* **Giả định 1.1:** Giảng viên sẵn sàng từ bỏ quy trình điểm danh truyền thống/LMS để chuyển sang dùng ứng dụng di động nếu thao tác mở phiên rút ngắn xuống dưới 5 giây (sử dụng Attendance Template)[cite: 13].
* **Giả định 1.2 (Cốt lõi):** Giảng viên tin tưởng và sẵn sàng bàn giao quyền điểm danh tạm thời cho Giảng viên dạy thay/Ban cán sự lớp thông qua Mã/Link an toàn thay vì cấp toàn quyền quản trị môn học trên LMS[cite: 13].

### Về Sinh viên (Người điểm danh)
* **Giả định 2.1 (Cốt lõi):** Sinh viên không thể hoặc khó có thể gian lận hệ thống khi kết hợp đồng thời Dynamic QR thời gian thực, Geofence GPS và Xác thực Sinh trắc học cục bộ (Local Biometrics/Face ID)[cite: 13].
* **Giả định 2.2:** Sinh viên sẵn sàng bật vị trí GPS và xác thực vân tay/khuôn mặt trên điện thoại cá nhân mà không lo ngại bị vi phạm quyền riêng tư hay theo dõi lịch sử di chuyển[cite: 13].

### Về Hạ tầng Kỹ thuật & Trải nghiệm Người dùng
* **Giả định 3.1:** Định vị GPS/Geofencing và mạng 4G/Wi-Fi tại phòng học có độ ổn định đủ tốt để không gây tắc nghẽn hoặc báo lỗi sai vị trí khi hàng chục sinh viên cùng điểm danh một lúc[cite: 13].
* **Giả định 3.2:** Cơ chế xác thực đa tầng không làm tăng thời gian điểm danh của sinh viên quá nhiều so với quét QR thông thường, giữ cho trải nghiệm lớp học không bị ngắt quãng[cite: 13].

---

## Giả định Cốt lõi nhất để kiểm tra (Riskiest Assumptions)

Nhóm quyết định chọn **2 Giả định cốt lõi** sau đây để đưa vào thực nghiệm/khảo sát kiểm tra[cite: 13]:

### Giả định Cốt lõi 1 (Về Mức độ Gian lận & Trải nghiệm GPS/Sinh trắc học)
> *"Hệ thống xác thực đa tầng (Dynamic QR + GPS Geofence + Sinh trắc học) chặn được gian lận hiệu quả mà không gây điểm nghẽn trải nghiệm hay từ chối nhầm sinh viên do lỗi kỹ thuật (mất mạng, định vị sai trong nhà)."*[cite: 13]
* **Lý do chọn:** Nếu hạ tầng GPS trong nhà báo sai hoặc việc bắt xác thực sinh trắc học gây ùn tắc/lỗi máy không hỗ trợ, người dùng (cả giảng viên lẫn sinh viên) sẽ ngay lập tức quay lại cách điểm danh thủ công[cite: 13].

### Giả định Cốt lõi 2 (Về Quyền riêng tư & Cơ chế Chuyển giao / Mất kết nối)
> *"Người dùng chấp nhận cơ chế bảo vệ quyền riêng tư (chỉ lưu kết quả 'Inside Geofence', không lưu tọa độ GPS chi tiết) và sẵn sàng chia sẻ trạng thái thiết bị (Heartbeat/Pin yếu) để làm bằng chứng hỗ trợ khi gặp sự cố."*[cite: 13]
* **Lý do chọn:** Tính năng bảo mật nếu gây cảm giác bị theo dõi sẽ bị người dùng phản đối; ngược lại nếu minh bạch sẽ giúp tăng niềm tin vào ứng dụng[cite: 13].