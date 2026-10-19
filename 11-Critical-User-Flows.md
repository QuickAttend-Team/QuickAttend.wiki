# 11. Critical User Flows & Wireframe Reference

Sơ đồ luồng người dùng thể hiện logic tương tác cốt lõi của ứng dụng QuickAttend cho cả 2 vai trò Giảng viên (Host) và Sinh viên (Guest).

---

## 11.1. User Flow của Giảng viên (Host Flow)

Luồng thể hiện thao tác khởi chạy phiên điểm danh 1 chạm và bàn giao quyền quản lý tạm thời cho giảng viên dạy thay.

```mermaid
flowchart TD
    A([Bắt đầu: Mở app QuickAttend]) --> B{Đã đăng nhập?}
    B -- Chưa --> C[Trang Đăng nhập / Đăng ký .edu]
    C --> B
    B -- Đã đăng nhập Host --> D[Màn hình Quản lý Mẫu Host Home]
    
    D --> E{Hành động của Host?}
    
    %% Luồng 1A: Khởi chạy điểm danh
    E -- Bấm nút Bắt đầu ngay 1 Chạm --> F[Hệ thống kích hoạt phiên điểm danh thời gian thực]
    F --> G[Màn hình Active Session: Hiển thị bộ đếm & Danh sách danh tính]
    G --> H[Host bấm Kết thúc & Đóng phiên] --> I([Hoàn tất phiên])
    
    %% Luồng 1B: Bàn giao quyền
    E -- Bấm Bàn giao quyền --> J[Mở Bottom Sheet Bàn giao quyền]
    J --> K[Nhập Email GV dạy thay & Chọn thời hạn]
    K --> L{Kiểm tra Email GV?}
    L -- Email không hợp lệ --> M[Báo lỗi: Email không tồn tại] --> K
    L -- Hợp lệ --> N[Xác nhận bàn giao quyền thành công]
    N --> O[Mẫu tự động xuất hiện trên App của GV dạy thay] --> I