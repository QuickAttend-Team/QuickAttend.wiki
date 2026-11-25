## 1. Tổng quan Sản phẩm & Vấn đề cần giải quyết
**QuickAttend** là ứng dụng di động điểm danh một chạm kết hợp cơ chế bàn giao phiên điểm danh tạm thời, được thiết kế chuyên biệt cho môi trường giảng đường đại học (ĐHBK TP.HCM — môn CO3043).

Từ kết quả khảo sát người dùng thực tế ở Milestone 1 ($N=8$) và đối chiếu 5 giải pháp thay thế, nhóm xác định 3 nút thắt lớn của việc điểm danh hiện nay (điểm danh giấy, mã QR tĩnh, Google Form, hệ thống LMS):
1. **Thao tác thiết lập cồng kềnh:** Giảng viên mất 1–5 phút mỗi đầu buổi để cấu hình lại lớp học, phòng học và danh sách.
2. **Bàn giao giảng dạy bất tiện:** Khi đổi phòng đột xuất hoặc nhờ giảng viên dạy thay/trợ giảng điểm danh hộ, việc cấp quyền quản trị trên LMS rất rườm rà và tiềm ẩn rủi ro bảo mật.
3. **Gian lận điểm danh hộ:** Mã QR tĩnh và link Google Form dễ bị chụp ảnh gửi ra ngoài lớp học để bạn bè điểm danh giùm.

---

## 2. Đối tượng Người dùng & Giá trị Cốt lõi (UVP)
* **Giảng viên / Trợ giảng (Host):** Xác thực tài khoản qua email trường (`.edu` / `.edu.vn`). Khởi tạo phiên điểm danh chỉ trong **dưới 5 giây (1 chạm)** từ các mẫu đã lưu sẵn và ủy quyền dạy thay tức thì qua email đồng nghiệp.
* **Sinh viên (Guest):** Tài khoản được gắn chặt vào mã phần cứng (Hardware UUID) của 1 điện thoại cá nhân duy nhất. Điểm danh thành công trong **dưới 3 giây (1 chạm)** khi ngồi đúng phạm vi phòng học (`20m / 50m / 100m`), không cần mở camera quét mã hay gõ biểu mẫu.
* **Cam kết Bảo mật Quyền riêng tư (Privacy-First):** Hệ thống chỉ tính toán khoảng cách Haversine tại thời điểm điểm danh và lưu duy nhất trạng thái Đạt/Không đạt (`is_inside_geofence`), tuyệt đối không theo dõi hay lưu lịch sử vị trí cá nhân của sinh viên.

---

## 3. Phạm vi Tính năng MVP đã Tinh chỉnh (US01–US08)
* **Nhóm A — Xác thực & Khóa Thiết bị:**
  * **US01:** Đăng ký tài khoản Giảng viên bằng email `.edu` / `.edu.vn`, tự động cấp quyền `ROLE_HOST`.
  * **US02:** Đăng ký Sinh viên kèm liên kết mã phần cứng thiết bị (Hardware UUID Binding) chống mượn máy điểm danh hộ.
* **Nhóm B — Tính năng cho Giảng viên (Host):**
  * **US03:** Tạo và lưu sẵn Mẫu ca học (Tên môn, phòng học, tọa độ tâm phòng, bán kính GPS tùy chọn `20m / 50m / 100m`).
  * **US04:** Khởi chạy phiên điểm danh 1 chạm từ thẻ mẫu đã lưu kèm đồng hồ đếm ngược.
  * **US05:** Bàn giao quyền quản lý phiên tạm thời qua email `.edu.vn` cho giảng viên dạy thay (tự động thu hồi khi hết ca).
  * **US06:** Bảng giám sát sĩ số theo thời gian thực (tỉ lệ phần trăm có mặt, danh sách hợp lệ và cảnh báo ngoài vùng GPS).
* **Nhóm C — Tính năng cho Sinh viên (Guest):**
  * **US07:** Điểm danh 1 chạm bằng GPS ngầm (`ĐIỂM DANH NGAY`) hoàn tất trong dưới 3 giây.
  * **US08:** Xác thực đa yếu tố (GPS + Hardware UUID) & Bottom Sheet phản hồi tức thì (Tích xanh kèm giờ:phút:giây khi thành công; Báo đỏ kèm khoảng cách lệch khi ngoài vùng; Báo cam khi sai thiết bị).

---

## 4. Cập nhật Luồng Người dùng Cốt lõi (Updated User Flows)

### 4.1. Luồng Sinh viên Điểm danh 1 chạm & Xử lý Ngoại lệ
```mermaid
sequenceDiagram
    autonumber
    actor SV as Sinh viên (Guest)
    participant App as Ứng dụng QuickAttend
    participant CamBien as GPS & Mã Phần cứng
    participant Server as Bộ Xác thực Hệ thống

    SV->>App: Bấm nút tròn lớn "ĐIỂM DANH NGAY"
    App->>App: Chuyển sang trạng thái Đang tải (Loading)
    App->>CamBien: Yêu cầu quyền vị trí ngầm & Hardware UUID
    alt Từ chối cấp quyền Vị trí
        App-->>SV: Hiện thông báo yêu cầu mở Cài đặt vị trí
    else Đã cấp quyền Vị trí
        CamBien-->>App: Trả về tọa độ (lat, lng) + device_uuid
        alt Mất kết nối Internet (Wi-Fi/4G)
            App-->>SV: Lưu vào Hàng đợi Ngoại tuyến & hiện Banner vàng ("Đã lưu tạm, sẽ đồng bộ khi có mạng")
        else Có kết nối mạng
            App->>Server: Gửi yêu cầu xác thực điểm danh
            alt Trong bán kính phòng & Đúng thiết bị
                App-->>SV: Hiện Bottom Sheet Tích Xanh ("Điểm danh thành công - hh:mm:ss")
            else Ngoài bán kính phòng học
                App-->>SV: Hiện Bottom Sheet Báo Đỏ ("Ngoài phạm vi phòng học - lệch Xm" + nút Thử lại)
            else Thiết bị không khớp tài khoản
                App-->>SV: Hiện Cảnh báo Cam ("Tài khoản đã liên kết với thiết bị khác")
            end
        end
    end
```

### 4.2. Luồng Giảng viên Khởi chạy 1 chạm & Bàn giao Phiên
1. **Chọn Mẫu ca học:** Giảng viên mở màn hình chính hiển thị danh sách thẻ môn học đã lưu (`VD: H6-602 | Bán kính 20m`).
2. **Khởi chạy 1 chạm:** Bấm nút **"Bắt đầu ngay (1 chạm)"** $\rightarrow$ Chuyển thẳng sang màn hình Giám sát Phiên đang hoạt động với đồng hồ đếm ngược và bộ đếm sĩ số thời gian thực (`42/50 Sinh viên - 84%`).
3. **Luồng phụ — Bàn giao quyền tạm thời:** Bấm nút **"Ủy quyền"** $\rightarrow$ Nhập email `.edu.vn` của giảng viên dạy thay và chọn thời hạn (`2h / 4h / 8h`) $\rightarrow$ Hệ thống xác nhận bàn giao tức thì.

---

## 5. Giải trình các Thay đổi Quan trọng so với Assignment 1
1. **Áp dụng nguyên tắc Privacy-First cho GPS:** Thay vì lưu lịch sử tọa độ GPS của sinh viên lên máy chủ, nhóm tinh chỉnh luồng thiết kế chỉ trả về kết quả Đạt/Không đạt kèm độ lệch mét ở màn hình báo lỗi để giải tỏa hoàn toàn lo ngại quyền riêng tư đã thu thập ở Assignment 1.
2. **Bổ sung trạng thái Ngoại tuyến (Offline Queue Banner):** Kết quả khảo sát ở Assignment 1 cho thấy 50% sinh viên gặp sự cố rớt mạng Wi-Fi/4G trong phòng học kín. Nhóm đã thiết kế thêm trạng thái lưu tạm ngoại tuyến rõ ràng trên giao diện để sinh viên yên tâm không bị mất lượt điểm danh.
3. **Linh hoạt 3 mức bán kính (`20m / 50m / 100m`):** Thay vì cố định 1 mức bán kính dễ gây từ chối nhầm do trôi GPS trong nhà nhiều tầng, giao diện Giảng viên cho phép chọn nhanh 3 mức bán kính phù hợp với quy mô phòng lab hoặc giảng đường lớn.