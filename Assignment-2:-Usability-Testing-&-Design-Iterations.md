## 1. Kế hoạch & Kịch bản Kiểm thử
* **Phương pháp:** Kiểm thử tương tác trực tiếp và từ xa thông qua **Figma Interactive Prototype** của QuickAttend.
* **Đối tượng tham gia:** 03 người dùng thực tế bên ngoài nhóm dự án (sinh viên đại diện cho người dùng mục tiêu). Danh tính người tham gia được ẩn danh thành `P1`, `P2`, `P3` để bảo vệ quyền riêng tư.
* **3 Nhiệm vụ đại diện (Tasks) yêu cầu người dùng thực hiện:**
  * **Nhiệm vụ 1 (Sinh viên — Điểm danh 1 chạm):** Từ màn hình chính của Sinh viên, tìm và thực hiện thao tác điểm danh rồi kiểm tra thông tin xác nhận.
  * **Nhiệm vụ 2 (Giảng viên — Mở ca & Ủy quyền):** Chọn mẫu môn học có sẵn để bắt đầu phiên điểm danh, sau đó tìm chức năng ủy quyền cho giảng viên khác.
  * **Nhiệm vụ 3 (Xử lý sự cố):** Đọc hiểu thông báo khi hệ thống báo lỗi "Ngoài phạm vi phòng học" hoặc "Mất kết nối mạng" và thực hiện thao tác thử lại.

---

## 2. Kết quả Ghi nhận từ 03 Người dùng Kiểm thử

| Mã người dùng | Thông tin (Ẩn danh) | Nhiệm vụ 1 (Điểm danh 1 chạm) | Nhiệm vụ 2 (Mở ca & Ủy quyền) | Nhiệm vụ 3 (Xử lý lỗi) | Quan sát thao tác & Phản hồi trực tiếp |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1** | *(VD: SV năm 3 ĐHBK)* | *(Đạt / Thời gian: ...s)* | *(Đạt / Thời gian: ...s)* | *(Đạt)* | *"[Ghi nguyên văn góp ý thực tế của P1 vào đây]"* |
| **P2** | *(VD: SV năm 2 ngoài nhóm)* | *(Đạt / Thời gian: ...s)* | *(Đạt / Thời gian: ...s)* | *(Gặp khó khăn ở...)* | *"[Ghi nguyên văn góp ý thực tế của P2 vào đây]"* |
| **P3** | *(VD: Bạn ngoài nhóm)* | *(Đạt / Thời gian: ...s)* | *(Đạt / Thời gian: ...s)* | *(Đạt)* | *"[Ghi nguyên văn góp ý thực tế của P3 vào đây]"* |

### Bằng chứng Kiểm thử (Ảnh chụp / Ghi chú thực tế)
* *(Chèn ảnh chụp buổi test / tin nhắn góp ý đã che tên người tham gia lúc 23h15)*

---

## 3. Phân tích Vấn đề & Cải tiến Thiết kế (Design Iterations)

Từ những khó khăn quan sát được và góp ý trực tiếp của 3 người dùng thử nghiệm, nhóm đã tiến hành chỉnh sửa và nâng cấp giao diện như sau:

| STT | Vấn đề phát hiện ở Bản mẫu đầu (Trước) | Bằng chứng thu thập được | Giải pháp Cải tiến đã thực hiện (Sau) |
| :---: | :--- | :--- | :--- |
| **1** | *(VD: Ở màn hình báo lỗi ngoài vùng GPS, người dùng không biết mình đang đứng lệch bao nhiêu mét và bấm gì tiếp theo)* | *(Ghi nhận phản hồi từ người dùng trong buổi test)* | *(Bổ sung dòng hiển thị khoảng cách lệch cụ thể kèm nút bấm "Thử lại vị trí" nổi bật trên Bottom Sheet màu đỏ)* |
| **2** | *(Điền thêm cải tiến thứ 2 nếu phát hiện thêm trong lúc test)* | *(Ghi nhận từ P1/P2/P3)* | *(Mô tả chi tiết thay đổi trên Figma)* |