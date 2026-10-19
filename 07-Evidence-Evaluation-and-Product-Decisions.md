# 7. Evidence Evaluation & Product Decisions

Dựa trên kết quả khảo sát thực tế thu thập từ người dùng (8 câu trả lời định lượng và 4 phản hồi định tính), nhóm đưa ra các quyết định điều chỉnh sản phẩm theo mô hình **Keep / Revise / Reject**[cite: 13]:

## Tổng hợp bằng chứng khảo sát thực tế
* **100%** người tham gia đã từng điểm danh và từng đóng vai trò quản lý/sinh viên[cite: 13].
* **Sự cố phổ biến nhất:** Mạng yếu/Wi-Fi kém (50%), QR đổi quá nhanh/màn hình lóa (50%), GPS báo sai vị trí trong nhà/tầng cao (37.5%)[cite: 13].
* **Giải quyết sự cố kỹ thuật:** 62.5% báo ngay cho GV/Ban cán sự để điểm danh bù[cite: 13].
* **Sinh trắc học:** 50% hoàn toàn ủng hộ, 25% e ngại riêng tư, 12.5% thấy phiền[cite: 13].
* **Cảnh báo Heartbeat/Pin yếu:** 75% đánh giá RẤT HỮU ÍCH[cite: 13].
* **Lưu trữ GPS:** 75% RẤT HÀI LÒNG với việc chỉ lưu "Inside Geofence"[cite: 13].
* **Phát hiện Root/Jailbreak (Impossible Travel):** 75% đánh giá RẤT HỢP LÝ[cite: 13].
* **Bluetooth/Beacon:** 50% sẵn sàng bật, 37.5% chỉ bật khi cần[cite: 13].
* **Phản hồi định tính:** Lo ngại việc xác thực 3 lớp gây nghẽn, máy không hỗ trợ sinh trắc học, mất mạng; đề xuất bổ sung cơ chế Fallback[cite: 13].

---

## Bảng Quyết định Sản phẩm (Keep / Revise / Reject Matrix)

| Tính năng / Hướng tiếp cận | Bằng chứng từ khảo sát (Evidence) | Quyết định (Decision) | Hành động cụ thể (Action Items) |
| :--- | :--- | :---: | :--- |
| **1. Dynamic QR Code & Attendance Template** | 50% gặp lỗi mã QR đổi quá nhanh/máy chiếu lóa. Tuy nhiên 100% có nhu cầu tạo phiên nhanh[cite: 13]. | **REVISE** | Điều chỉnh chu kỳ làm mới QR phù hợp (ví dụ: 10–15s thay vì quá nhanh), hỗ trợ tăng độ tương phản QR trên màn hình di động/máy chiếu[cite: 13]. |
| **2. Chỉ lưu kết quả 'Inside Geofence'** | 75% rất hài lòng vì đảm bảo quyền riêng tư vị trí cá nhân[cite: 13]. | **KEEP** | Giữ nguyên kiến trúc chỉ lưu trạng thái Boolean (True/False) về Geofence thay vì ghi nhận lịch sử tọa độ GPS[cite: 13]. |
| **3. Cảnh báo Heartbeat / Pin yếu / Mất kết nối** | 75% đánh giá rất hữu ích giúp bảo vệ quyền lợi sinh viên khi hết pin/sập nguồn giữa buổi[cite: 13]. | **KEEP** | Phát triển tính năng tự động gửi tín hiệu Heartbeat định kỳ nhẹ về máy giảng viên[cite: 13]. |
| **4. Phát hiện Root/Jailbreak & Impossible Travel** | 75% đồng ý là rất hợp lý để ngăn chặn Fake GPS và gian lận[cite: 13]. | **KEEP** | Giữ lớp bảo mật phát hiện thiết bị can thiệp ROM/Root để đánh dấu rủi ro[cite: 13]. |
| **5. Quét tín hiệu Beacon / Wi-Fi lớp học** | 87.5% sẵn sàng bật (50% bật liên tục, 37.5% bật khi điểm danh)[cite: 13]. | **KEEP** | Tích hợp bổ sung Bluetooth Beacon/Wi-Fi BSSID để hỗ trợ định vị chính xác trong nhà[cite: 13]. |
| **6. Bắt buộc Sinh trắc học trên mọi máy** | 25% lo ngại riêng tư, 12.5% lo máy không có phần cứng hỗ trợ, phản hồi lo nghẽn trải nghiệm[cite: 13]. | **REVISE** | Không bắt buộc 100% sinh viên quét sinh trắc học mọi buổi. Chuyển thành cơ chế điểm danh đa tầng linh hoạt: Chỉ yêu cầu Sinh trắc học đối với các tài khoản bị hệ thống đánh dấu rủi ro (Root/Jailbreak, GPS bất thường)[cite: 13]. |
| **7. Quy trình Điểm danh đa tầng cứng nhắc** | Góp ý định tính 100% yêu cầu phải có Cơ chế Fallback khi mất mạng, phòng kín mất GPS hoặc tắc nghẽn[cite: 13]. | **REVISE** | Thêm cơ chế Fallback đa tầng (Offline Mode / Manual Approval): Cho phép điểm danh lưu tạm bộ nhớ cục bộ (Offline) rồi đồng bộ sau, hoặc gửi yêu cầu xác nhận nhanh 1-chạm qua máy Giảng viên/Ban cán sự[cite: 13]. |
| **8. Bắt buộc lưu trữ Sinh trắc học lên Server** | Nguy cơ vi phạm quyền riêng tư và lo ngại của người dùng[cite: 13]. | **REJECT** | Từ bỏ hoàn toàn việc đẩy dữ liệu sinh trắc học lên Server. Chỉ sử dụng API sinh trắc học cục bộ của thiết bị (Local Device Auth)[cite: 13]. |