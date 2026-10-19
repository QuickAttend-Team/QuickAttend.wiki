# 10. User Stories

Dưới đây là danh sách User Stories chi tiết đại diện cho các tính năng thuộc phạm vi MVP của QuickAttend, được viết theo đúng chuẩn `As a [user], I want to [goal], so that [value]`.

---

## 1. Nhóm A: Đăng ký & Định danh Tự động (Authentication & Onboarding)

### US01 - Đăng ký tài khoản Giảng viên bằng Email trường
* **User Story:** As a **Giảng viên (Host)**, I want to **đăng ký tài khoản bằng email định danh của trường (.edu / .edu.vn)**, so that **hệ thống tự động xác minh vai trò giảng viên và cho phép tôi tạo các mẫu điểm danh**.
* **Acceptance Criteria:**
  * Form đăng ký yêu cầu nhập email có đuôi trường cấp.
  * Hệ thống gửi mã/link xác thực về email trường.
  * Sau khi kích hoạt, tài khoản được cấp quyền "Host".

### US02 - Đăng ký & Khóa thiết bị Sinh viên (Multi-Factor Hardware Binding)
* **User Story:** As a **Sinh viên (Khách)**, I want to **đăng ký tài khoản bằng email sinh viên và liên kết trực tiếp với thiết bị di động cá nhân**, so that **tôi có thể điểm danh nhanh chóng mà không lo bị kẻ khác mạo danh**.
* **Acceptance Criteria:**
  * Yêu cầu nhập Mã số sinh viên (MSSV) và Email sinh viên.
  * Hệ thống tự động ghi nhận Identifier (UUID) của thiết bị trong lần đăng nhập đầu tiên.

---

## 2. Nhóm B: Phía Host - Quản lý Mẫu & Khởi chạy Phiên (Host Features)

### US03 - Tạo & Lưu mẫu điểm danh ca học (Pre-Saved Templates)
* **User Story:** As a **Giảng viên (Host)**, I want to **tạo và lưu sẵn các mẫu điểm danh (bao gồm tên môn, phòng học, bán kính GPS)**, so that **tôi không phải thiết lập lại các thông số này ở mỗi buổi học trên lớp**.
* **Acceptance Criteria:**
  * Cho phép nhập: Tên môn, Phòng học, Bán kính GPS (ví dụ: 20m, 50m).
  * Cho phép bấm "Lấy vị trí hiện tại" để lưu tọa độ tâm của phòng học.
  * Mẫu được lưu vào danh sách ở Màn hình chính của Giảng viên.

### US04 - Khởi chạy phiên điểm danh 1 chạm (One-Tap Attendance Launch)
* **User Story:** As a **Giảng viên (Host)**, I want to **bắt đầu phiên điểm danh chỉ với 1 nút bấm từ mẫu đã lưu**, so that **tôi có thể tiến hành điểm danh ngay lập tức mà không làm gián đoạn thời gian giảng dạy**.
* **Acceptance Criteria:**
  * Mỗi thẻ mẫu có nút to "Bắt đầu ngay (1 chạm)".
  * Bấm nút sẽ mở ngay phiên điểm danh và đồng hồ đếm ngược thời gian.

### US05 - Bàn giao quyền quản lý tạm thời (Temporary Delegation)
* **User Story:** As a **Giảng viên (Host)**, I want to **chia sẻ quyền quản lý phiên điểm danh tạm thời cho giảng viên dạy thay bằng cách nhập email của họ**, so that **giảng viên dạy thay có thể mở lớp điểm danh mà không cần tạo lại danh sách hay mẫu mới**.
* **Acceptance Criteria:**
  * Có tùy chọn "Bàn giao quyền" tại thẻ mẫu hoặc phiên đang mở.
  * Nhập email giảng viên thay thế và chọn thời hạn (ví dụ: Chỉ ca hôm nay).
  * Giảng viên dạy thay nhận được thông báo và thấy mẫu lớp đó trong giao diện của mình.

### US06 - Theo dõi tiến độ điểm danh thời gian thực (Active Session Monitoring)
* **User Story:** As a **Giảng viên (Host)**, I want to **xem số lượng và danh sách sinh viên đã điểm danh hợp lệ theo thời gian thực**, so that **tôi nắm được sĩ số lớp học ngay lập tức**.
* **Acceptance Criteria:**
  * Hiển thị tỉ lệ (ví dụ: 42/50 sinh viên).
  * Cập nhật danh sách sinh viên hợp lệ / thất bại (do ngoài vùng GPS) ngay khi sinh viên bấm điểm danh.

---

## 3. Nhóm C: Phía Guest - Điểm danh Nhanh (Student Features)

### US07 - Điểm danh 1 chạm bằng định vị vị trí (GPS-Based One-Tap Attendance)
* **User Story:** As a **Sinh viên (Khách)**, I want to **điểm danh chỉ bằng 1 nút bấm duy nhất trên màn hình**, so that **tôi có thể hoàn thành việc điểm danh trong chưa đầy 3 giây khi đã ngồi trong phòng học**.
* **Acceptance Criteria:**
  * Màn hình chính của sinh viên chỉ có 1 nút bấm lớn "ĐIỂM DANH NGAY".
  * Bấm nút sẽ tự động kích hoạt vị trí GPS ngầm và khớp với tọa độ ca học đang mở.

### US08 - Xác thực đa yếu tố & Nhận kết quả tức thì (Multi-Factor Verification & Feedback)
* **User Story:** As a **Sinh viên (Khách)**, I want to **xác nhận thông tin ca học và nhận thông báo kết quả điểm danh ngay trên màn hình**, so that **tôi chắc chắn rằng lượt điểm danh của mình đã được hệ thống ghi nhận thành công**.
* **Acceptance Criteria:**
  * Popup hiển thị tên môn học/phòng học tự khớp qua GPS.
  * Hiển thị thông báo tích xanh "Điểm danh thành công" kèm mốc thời gian rõ ràng nếu vị trí nằm trong bán kính hợp lệ.
  * Hiển thị thông báo lỗi cụ thể nếu nằm ngoài vùng GPS phòng học.