# 12. Project Plan & Traceability Matrix

## 12.1. Cấu trúc Quản trị Dự án (Project Foundation)
* **GitHub Organization:** https://github.com/orgs/QuickAttend-Team/dashboard
* **GitHub Project Board:** https://github.com/orgs/QuickAttend-Team/projects/1/views/1
* **Quy trình làm việc (Workflow):** `Backlog` → `To Do` → `In Progress` → `Review` → `Done`
* **Các cột mốc (Milestones):**
  1. `M1: Product Discovery & Foundation` (Hoàn thành nghiên cứu, chốt MVP & khởi tạo dự án)
  2. `M2: UI/UX & Architecture Design` (Thiết kế giao diện và kiến trúc kỹ thuật)
  3. `M3: QuickAttend MVP Implementation` (Phát triển các tính năng cốt lõi của MVP)

---

## 12.2. Ma trận Truy vết (Traceability Matrix)
Bảng dưới đây chứng minh sự liên kết chặt chẽ từ bằng chứng nghiên cứu thực tế đến từng tác vụ kỹ thuật trên GitHub Project:

| 1. Evidence (Bằng chứng) | 2. User Need (Nhu cầu người dùng) | 3. Requirement (Yêu cầu hệ thống) | 4. User Story (Câu chuyện người dùng) | 5. MVP Feature (Tính năng MVP) | 6. User Flow (Luồng người dùng) | 7. Development Task (GitHub Issue) |
| :--- | :--- | :--- | :--- | :--- | :--- | :--- |
| Khảo sát/phỏng vấn GV cho thấy việc cấu hình lại phiên điểm danh mỗi khi đổi phòng hoặc lịch học trên LMS/Google Form mất nhiều thao tác. | Giảng viên cần tái sử dụng thông tin lớp học để mở phiên điểm danh ngay tại lớp mà không cần mở laptop. | Hệ thống phải lưu trữ mẫu lớp học (phòng, tọa độ GPS, DSSV) và cho phép khởi tạo phiên kèm mã QR động bằng 1 chạm. | *As a* Giảng viên, *I want to* tạo phiên điểm danh từ mẫu lưu sẵn chỉ với 1 chạm, *so that* tôi có thể bắt đầu điểm danh trong vòng 30 giây ngay trên điện thoại. | **Attendance Template** & **One-Tap Setup + Dynamic QR** | **Flow 1:** Host khởi chạy / bàn giao phiên điểm danh | Issue `#3` (`[Discovery] Khảo sát & Phỏng vấn giảng viên về nỗi đau điểm danh`) |
| Phỏng vấn thực tế với GV/TA khi có người dạy thay: việc chia sẻ quyền trên LMS phức tạp và rủi ro lộ quyền quản trị cả môn học. | Giảng viên chính cần chuyển quyền điểm danh buổi học đó cho người dạy thay một cách nhanh chóng và an toàn. | Hệ thống cho phép ủy quyền (delegation) tạm thời cho một tài khoản Host khác chỉ trong phạm vi phiên điểm danh được chọn. | *As a* Giảng viên chính, *I want to* chuyển giao tạm thời phiên điểm danh cho giáo viên dạy thay, *so that* lớp vẫn điểm danh được trong dưới 1 phút mà không cần cấp toàn quyền môn học. | **Temporary Teacher Handover (Delegation)** | **Flow 1:** Host khởi chạy / bàn giao phiên điểm danh | Issue `#4` (`[Strategy] Đánh giá giả định cốt lõi & Hoàn thiện Business Canvas 3x3`) |
| Phân tích giải pháp hiện tại (điểm danh giấy, QR tĩnh, Google Form) cho thấy sinh viên dễ dàng chụp ảnh QR gửi ra ngoài để điểm danh hộ. | Giảng viên cần đảm bảo sinh viên thực sự có mặt tại phòng học nhưng thao tác của sinh viên vẫn phải cực nhanh. | Hệ thống yêu cầu quét QR động qua camera thiết bị cá nhân đồng thời đối chiếu tọa độ GPS của sinh viên với vị trí phòng học. | *As a* Sinh viên, *I want to* quét mã QR trên màn hình của giảng viên kết hợp xác thực vị trí tự động, *so that* tôi hoàn thành điểm danh nhanh chóng và minh bạch tại lớp. | **1-Tap QR Scan + GPS Verification** | **Flow 2:** Sinh viên 1-Tap + GPS Verification | Issue `#5` (`[BA] Xây dựng Impact-Effort Matrix, User Stories & 2 User Flows`) |
| Quan sát lớp học thực tế: Giảng viên cần biết ngay số lượng sinh viên vắng/có mặt tại lớp để nắm tình hình buổi học. | Giảng viên cần màn hình theo dõi kết quả cập nhật trực tiếp và chủ động đóng phiên khi hết giờ. | Hệ thống cập nhật trạng thái điểm danh theo thời gian thực lên màn hình Host và cho phép lưu/kết thúc phiên. | *As a* Giảng viên (hoặc GV dạy thay), *I want to* xem danh sách sinh viên đã điểm danh theo thời gian thực và kết thúc phiên, *so that* tôi kiểm soát được sĩ số lớp ngay lập tức. | **Real-time Attendance Tracking & Session Control** | **Flow 1:** Host khởi chạy / bàn giao phiên điểm danh | Issue `#6` (`[Foundation] Thiết lập GitHub Organization, Project Board & Traceability Matrix`) |