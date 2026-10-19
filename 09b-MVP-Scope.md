# 9b. MVP Scope and Prioritization

Để đảm bảo tính khả thi của dự án trong thời gian môn học mà vẫn kiểm chứng hiệu quả giá trị cốt lõi đề xuất, MVP của **QuickAttend** tập trung tối đa vào việc giải quyết bài toán ma sát khi điểm danh cho cả Giảng viên và Sinh viên.

---

## 9.1. Luồng giá trị cốt lõi & Mục tiêu chính

* **Mục tiêu chính của người dùng:**
  * **Giảng viên (Host):** Khởi chạy một phiên điểm danh trong chưa đầy 5 giây mà không làm gián đoạn thời gian giảng dạy, đồng thời dễ dàng bàn giao quyền quản lý điểm danh tạm thời cho giảng viên dạy thay khi cần thiết.
  * **Sinh viên (Guest):** Hoàn thành xác thực điểm danh trong vòng 3 giây chỉ với một thao tác chạm duy nhất khi đã có mặt tại lớp học.

* **Luồng giá trị cốt lõi (Core Value Path):**
  > Giảng viên chọn Mẫu lưu sẵn ➔ Bắt đầu phiên 1 chạm ➔ Sinh viên bấm "ĐIỂM DANH NGAY" ➔ Tự động kiểm tra vị trí GPS & Thiết bị ➔ Tức thì nhận xác nhận kết quả.

---

## 9.2. Xác định phạm vi MVP (MVP Scope Definition)

### 1. Tập Tính năng Tối thiểu Bắt buộc (In-Scope)

#### A. Đăng ký & Định danh Tự động
* **Tích hợp Email Trường (`.edu.vn`):** Đăng ký phân quyền theo vai trò dành cho Giảng viên và Sinh viên.
* **Xác thực Liên kết Thiết bị Phần cứng:** Tự động gắn liền tài khoản sinh viên với mã định danh thiết bị di động cá nhân để đảm bảo tính trung thực.

#### B. Chức năng cho Giảng viên (Host)
* **Mẫu Điểm danh Lưu sẵn:** Lưu trước phòng học, tọa độ mục tiêu và bán kính định vị GPS tùy chỉnh (ví dụ: 20m, 50m).
* **Khởi chạy Phiên 1 Chạm:** Bắt đầu phiên điểm danh thời gian thực ngay lập tức từ thẻ mẫu đã lưu.
* **Bàn giao Quyền Quản lý Tạm thời:** Chia sẻ quyền điểm danh tạm thời cho giảng viên dạy thay bằng cách nhập email trường của họ.
* **Tiến độ Điểm danh Thời gian thực:** Hiển thị bộ đếm số lượng trực tiếp và danh sách phân loại sinh viên hợp lệ / ngoài vùng GPS.

#### C. Chức năng cho Sinh viên (Guest)
* **Giao diện 1 Thao tác Duy nhất:** Bố cục tối giản với duy nhất một nút bấm nổi bật **"ĐIỂM DANH NGAY"**.
* **Xác thực GPS Tự động:** Kiểm tra vị trí địa lý ngầm so với tọa độ ca học đang mở của giảng viên.
* **Popup / Bottom Sheet Xác thực:** Phản hồi kết quả ngay lập tức kèm mốc thời gian chi tiết hoặc thông báo lỗi vị trí.

---

### 2. Các Tính năng Chủ động Loại bỏ khỏi MVP (Explicitly Excluded Features)

Để tránh phình to phạm vi (scope creep) và đảm bảo chất lượng hoàn thiện đúng thời hạn, các tính năng sau bị loại bỏ khỏi MVP:

* 🚫 **Nhắn tin / Chat trong App:** Việc tương tác giữa GV và SV đã có các kênh sẵn có đáp ứng tốt (Zalo, Email, LMS).
* 🚫 **Tích hợp Sổ điểm LMS:** Tự động đồng bộ API với Canvas/Moodle làm tăng độ phức tạp tích hợp với ít giá trị trong giai đoạn thử nghiệm ban đầu.
* 🚫 **Xuất Báo cáo Bảng biểu Nâng cao (PDF/Excel):** Thay thế bằng danh sách theo dõi trực tiếp trên màn hình cho giai đoạn MVP.
* 🚫 **Mã QR Tĩnh dự phòng:** Loại bỏ để duy trì đúng mô hình 1 chạm bằng GPS và ngăn chặn việc chụp ảnh chia sẻ mã từ xa.

---

## 9.3. Rủi ro Chính & Giả định Chưa Giải quyết

1. **Độ lệch GPS trong nhà (Indoor GPS Drift):**
   * *Rủi ro:* Các tòa nhà giảng đường nhiều tầng có thể làm giảm độ chính xác của GPS, gây ra hiện tượng từ chối vị trí nhầm.
   * *Giải pháp khắc phục:* Cho phép giảng viên linh hoạt điều chỉnh Bán kính GPS (20m / 50m / 100m) trực tiếp trong cài đặt mẫu.

2. **Truy cập Tải cao cùng lúc khi Mở phiên (High Concurrency):**
   * *Rủi ro:* Cùng lúc 50 - 100 sinh viên đồng loạt bấm nút điểm danh đầu giờ có thể gây nghẽn API server.
   * *Giải pháp khắc phục:* Tối ưu hóa dữ liệu gửi lên (payload nhẹ chỉ gồm tọa độ + mã thiết bị) và xử lý hàng đợi request hiệu quả ở backend.

---

## 9.4. Giải trình Lý do Chọn Phạm vi (Scope Justification)

Thay vì xây dựng một hệ thống quản lý lớp học cồng kềnh, MVP của QuickAttend được chủ động thu gọn xung quanh 3 cơ chế cốt lõi: **Mẫu lưu sẵn**, **Bàn giao tạm thời**, và **Xác thực GPS 1 chạm**.

Bằng cách loại bỏ các tính năng hành chính phức tạp, nhóm tập trung tối đa vào việc tối ưu tốc độ tương tác, độ tin cậy của xác thực vị trí và mang lại một sản phẩm hoàn chỉnh, sẵn sàng kiểm thử thực tế để xác minh giả định ban đầu của dự án.