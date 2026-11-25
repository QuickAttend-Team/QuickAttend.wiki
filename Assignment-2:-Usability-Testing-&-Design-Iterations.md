# Assignment 2: Usability Testing & Design Iterations

## 1. Kế hoạch & Kịch bản Kiểm thử
* **Phương pháp:** Kiểm thử tương tác từ xa qua **Figma Interactive Prototype** kết hợp xem luồng màn hình thực tế.
* **Đối tượng tham gia:** 03 sinh viên bên ngoài nhóm dự án (đại diện cho người dùng mục tiêu). Danh tính người tham gia được ẩn danh thành `P1`, `P2`, `P3` để đảm bảo quyền riêng tư.
* **3 Nhiệm vụ đại diện (Tasks) yêu cầu người dùng thực hiện:**
  * **Nhiệm vụ 1 (Sinh viên — Điểm danh 1 chạm):** Từ màn hình chính Sinh viên, quan sát giao diện và bấm nút `ĐIỂM DANH NGAY ->` để thực hiện điểm danh, sau đó kiểm tra phản hồi xác nhận.
  * **Nhiệm vụ 2 (Giảng viên — Mở ca & Ủy quyền):** Kiểm tra luồng chọn mẫu môn học, bấm `Bắt đầu ngay` để mở phiên điểm danh, theo dõi sĩ số và tìm chức năng `Bàn giao quyền cho GV dạy thay`.
  * **Nhiệm vụ 3 (Kiểm tra trạng thái GPS, lỗi & bảo mật):** Đánh giá khả năng nhận biết trạng thái định vị GPS (trong/ngoài vùng), xử lý khi gặp lỗi (ngoài vùng GPS, sai thiết bị, mất mạng) và tính an toàn khi hiển thị thông tin đăng nhập/hồ sơ.

---

## 2. Kết quả Ghi nhận từ 03 Người dùng Kiểm thử

| Mã người dùng | Thông tin (Ẩn danh) | Nhiệm vụ 1 (SV điểm danh 1 chạm) | Nhiệm vụ 2 (GV mở ca & ủy quyền) | Nhiệm vụ 3 (Trạng thái GPS & Bảo mật) | Quan sát thao tác & Phản hồi trực tiếp |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **P1 (N.Đ.N)** | Sinh viên ngoài nhóm | Hoàn thành thao tác chính, **gặp hẫng ở bước xác nhận** | **Đạt** (Luồng GV rõ ràng, dễ hiểu) | **Chưa đạt** (Thiếu báo khoảng cách/trạng thái ngoài vùng GPS) | *"Lúc mở app rồi nhấn Điểm danh ngay thì chưa có màn hình pop-up lên báo là thành công hay chưa. Giao diện cho sinh viên nhìn hơi ít, nếu có GPS thì nên thêm thông báo kiểu gần tới hay đang bị ở ngoài để dễ nhận biết hơn."* |
| **P2 (H.M.P)** | Sinh viên ngoài nhóm | Hoàn thành thao tác chính, **thiếu phản hồi kết quả** | **Đạt** (Giao diện GV ổn, đầy đủ thông tin) | **Gặp khó khăn** (Không rõ trạng thái sau khi bấm) | *"Hiện tại giao diện cho giáo viên đã ổn, phía bên sinh viên cần có thêm màn hình xác thực khi điểm danh có thành công hay không trước khi trở về màn hình chính để sinh viên biết được rõ tình trạng."* |
| **P3 (T.P.N)** | Sinh viên ngoài nhóm | Hoàn thành nhanh, **muốn thêm tính năng phụ trợ** | **Đạt** (Các tính năng bên GV khá ổn) | **Phát hiện vấn đề UI/Bảo mật** (Lộ mật khẩu trên màn hình) | *"Cái của sinh viên thấy hơi ít feature, thêm vào xíu feature đi; concept nhìn dịu nhưng còn hơi giống AI. Mấy feature bên Giảng viên khá ổn rồi, mà phần đăng nhập/profile nên ẩn mật khẩu đi, kiểu có mũi tên hay bấm vào mới hiện chứ để chành dành nhìn hơi kì."* |

### Bằng chứng Kiểm thử (Ảnh chụp góp ý thực tế)
* *(Chèn 3 ảnh chụp tin nhắn phản hồi từ P1, P2, P3 đã che avatar/tên hoặc tải lên thư mục Google Drive Research Evidence và gắn link tại đây)*

---

## 3. Phân tích Vấn đề, Trạng thái Lỗi & Cải tiến Thiết kế (Design Iterations)

Từ phản hồi thực tế của 3 người dùng thử nghiệm, nhóm đã tổng hợp **3 vấn đề trọng tâm**, chuẩn hóa **các trạng thái lỗi** và thực hiện cải tiến trên Figma như sau:

| STT | Vấn đề phát hiện ở Bản mẫu đầu (Trước) | Bằng chứng thu thập được | Giải pháp Cải tiến đã thực hiện (Sau) |
| :---: | :--- | :--- | :--- |
| **1** | **Thiếu màn hình/Bottom Sheet xác nhận & phản hồi trạng thái GPS cho Sinh viên:** Sau khi bấm `ĐIỂM DANH NGAY ->`, người dùng không thấy pop-up báo thành công hay thất bại, cũng không biết mình đang ở trong hay ngoài bán kính GPS. | **P1** và **P2** đều phản hồi thiếu pop-up xác thực kết quả và thiếu cảnh báo gần tới / ngoài phạm vi GPS. | Bổ sung **Bottom Sheet phản hồi tức thì** sau 1 chạm gồm 4 trạng thái rõ ràng: **(1) Tích xanh Thành công** (kèm giờ & phòng học), **(2) Cảnh báo Ngoài vùng GPS** (hiển thị khoảng cách lệch cụ thể, VD: *cách phòng 68m/50m* + nút `Thử lại vị trí`), **(3) Lỗi Sai thiết bị** (khóa Hardware UUID), và **(4) Lỗi Mất kết nối mạng** (lưu hàng đợi Offline Queue). |
| **2** | **Màn hình Sinh viên quá đơn điệu, thiếu thông tin theo dõi:** Sinh viên chỉ thấy duy nhất 1 thẻ ca học hiện tại nên trải nghiệm trống trải. | **P1** và **P3** đều nhận xét giao diện sinh viên hơi ít nội dung/tính năng so với giao diện Giảng viên. | Bổ sung thêm thẻ **Lịch sử điểm danh gần đây** (hiển thị trạng thái *Có mặt / Muộn*) và **Chỉ báo GPS trực quan** (khoảng cách tới phòng học theo thời gian thực) ngay dưới thẻ điểm danh chính, giữ thao tác chính vẫn là **1 chạm** mà không gây rối. |
| **3** | **Lộ thông tin mật khẩu & cắt chữ trên UI:** Ô mật khẩu trên màn hình Đăng nhập hiển thị văn bản rõ (`HCMUT@2024Secure`), đồng thời tên môn học ở thẻ Giảng viên bị cắt cụt (`Lập trình Mobile -`). | **P3** góp ý cần ẩn thông tin mật khẩu/tài khoản nhạy cảm và tinh chỉnh giao diện cho tự nhiên hơn. | **Ẩn mặc định mật khẩu** dưới dạng ký tự chấm tròn (`••••••••`) kèm nút con mắt bật/tắt; thu gọn phần tùy chọn đăng ký vai trò thành mục xổ xuống; mở rộng độ rộng tiêu đề môn học trên thẻ Giảng viên để hiển thị đầy đủ mã môn. |

---

## 4. Khai báo Sử dụng Công cụ AI (Generative AI Disclosure)
* Nhóm sử dụng công cụ AI hỗ trợ tổng hợp cấu trúc tài liệu, rà soát câu chữ và chuẩn hóa kịch bản kiểm thử dựa trên kết quả phỏng vấn/nhắn tin thực tế của 03 người dùng ngoài nhóm. Mọi quyết định thiết kế, luồng prototype và phản hồi kiểm thử đều do thành viên nhóm trực tiếp thực hiện và kiểm chứng.