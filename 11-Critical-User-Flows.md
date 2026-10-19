Luồng người dùng thể hiện logic tương tác cốt lõi của ứng dụng QuickAttend đồng thời cho cả 2 vai trò Giảng viên (Host) và Sinh viên (Guest) được thể hiện theo sơ đồ dưới đây, kèm theo đó là mockup, prototype cơ bản của dự án đính kèm là link Figma.

---

## 11.1. Sơ đồ Luồng Luồng Tương tác Tổng thể (End-to-End Critical User Flows)

```mermaid
flowchart TD
    %% KHỞI ĐỘNG VÀ PHÂN QUYỀN VAI TRÒ
    Start(["Bắt đầu: Mở app QuickAttend"]) --> AuthCheck{"Đã đăng nhập?"}
    AuthCheck -- "Chưa" --> Login["Trang Đăng nhập / Đăng ký .edu"]
    Login --> AuthCheck
    AuthCheck -- "Đã đăng nhập" --> RoleCheck{"Vai trò người dùng?"}

    %% ==========================================
    %% LUỒNG 1: GIẢNG VIÊN (HOST FLOW)
    %% ==========================================
    RoleCheck -- "Giảng viên (Host)" --> HostHome["Màn hình Quản lý Mẫu Host Home"]
    HostHome --> HostAction{"Hành động của Host?"}

    %% Sub-flow 1A: Khởi chạy điểm danh
    HostAction -- "Bấm Bắt đầu ngay 1 Chạm" --> StartSession["Hệ thống kích hoạt phiên điểm danh"]
    StartSession --> ActiveSession["Màn hình Active Session: Hiển thị bộ đếm"]
    ActiveSession --> CloseSession["Host bấm Kết thúc & Đóng phiên"] --> HostEnd(["Hoàn tất phiên điểm danh"])

    %% Sub-flow 1B: Bàn giao quyền
    HostAction -- "Bấm Bàn giao quyền" --> DelegateSheet["Mở Bottom Sheet Bàn giao quyền"]
    DelegateSheet --> InputDelegate["Nhập Email GV dạy thay & Chọn thời hạn"]
    InputDelegate --> CheckEmail{"Kiểm tra Email GV?"}
    CheckEmail -- "Email không hợp lệ" --> EmailError["Báo lỗi: Email không tồn tại"] --> InputDelegate
    CheckEmail -- "Hợp lệ" --> ConfirmDelegate["Xác nhận bàn giao quyền thành công"]
    ConfirmDelegate --> SyncApp["Mẫu xuất hiện trên App của GV dạy thay"] --> HostEnd

    %% ==========================================
    %% LUỒNG 2: SINH VIÊN (GUEST FLOW)
    %% ==========================================
    RoleCheck -- "Sinh viên (Guest)" --> GuestHome["Màn hình Guest Home: Nút ĐIỂM DANH NGAY"]
    GuestHome --> TapAttendance["Sinh viên chạm nút ĐIỂM DANH NGAY"]
    
    TapAttendance --> TriggerGPS["Hệ thống kích hoạt GPS & Định danh thiết bị"]
    TriggerGPS --> MatchSession{"Nhận diện ca học đang mở?"}

    MatchSession -- "Không tìm thấy" --> NoSession["Báo lỗi: Không có ca học đang mở"] --> GuestHome

    MatchSession -- "Tìm thấy ca học khớp GPS" --> VerifySheet["Mở Bottom Sheet Xác thực Đa yếu tố"]
    VerifySheet --> GPSCheck{"Kiểm tra vị trí GPS trong bán kính?"}

    GPSCheck -- "Ngoài bán kính" --> GPSOutOfRange["Báo lỗi: Nằm ngoài phạm vi phòng học"]
    GPSOutOfRange --> RetryCheck{"Cho phép Thử lại?"}
    RetryCheck -- "Có" --> TapAttendance
    RetryCheck -- "Không" --> StudentEnd(["Kết thúc"])

    GPSCheck -- "Vị trí hợp lệ" --> DeviceCheck{"Kiểm tra Định danh Thiết bị?"}
    DeviceCheck -- "Không trùng khớp" --> DeviceError["Báo lỗi: Tài khoản liên kết thiết bị khác"] --> StudentEnd
    DeviceCheck -- "Hợp lệ" --> RecordAttendance["Ghi nhận điểm danh thành công"]
    RecordAttendance --> SuccessPopup["Hiển thị Popup Tích xanh + Mốc thời gian"] --> StudentEnd 