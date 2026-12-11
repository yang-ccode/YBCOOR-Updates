<img src="../assets/ybcoor-icon-128.png" alt="YBCOOR" width="48" height="48">

# YBCOOR Edit / Architect 3.1.2 — Revit 2022–2026

Tích hợp trong **YBCOOR 4.6.3**. Cả hai group đều dùng menu xổ xuống:

- **Edit → Edit:** 13 lệnh chỉnh sửa và quản lý thép, coffa, Detail Item.
- **Architect → Architect:** Tính Gờ Chỉ và Xử Lý Excel.

Đã bỏ ba nút Bổ Trụ Rebar, Lanh Tô Rebar và Rebar Foundation khỏi ribbon. Icon menu và lệnh dùng nền xanh, nét trắng đồng bộ với các group YBCOOR. Đã sửa đường dẫn module của Check Rebar. Từ 4.6.3, Detail Item dùng định danh DLL/class riêng để tránh xung đột với DetailItem của IDD cũ. Bộ cài xử lý manifest Detail Item có cả Application và Command; đóng hẳn và mở lại Revit sau cập nhật.

Trong Revit, chọn **YBCOOR → Updates → Check Updates**, cập nhật và mở lại Revit theo thông báo. Bộ cài chung tự chọn DLL đúng năm; không cần cài Edit riêng hoặc chép manifest thủ công.

- [Bộ cài YBCOOR 4.6.3](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/v4.6.3)
- [Hướng dẫn tiếng Việt](HUONG_DAN.html)
- [Danh mục và checksum](catalog.json)
- [Thay đổi Edit 3.1.2](releases/3.1.2.md)

Máy chưa có YBCOOR: tải ZIP suite, giải nén toàn bộ rồi chạy bộ cài trong gói. Revit 2022–2024 dùng .NET Framework 4.8; Revit 2025–2026 dùng .NET 8. Bộ cài giữ các thành phần hiện có và sao lưu/vô hiệu đăng ký IDD cũ được nhận diện trong thư mục add-in của tài khoản hiện tại.

| Menu | Tool | Phạm vi |
|---|---|---|
| Edit | Tô Đầu Dầm | Tô màu hai mặt đầu dầm giao cắt. |
| Edit | Hiện Rebar | Hiển thị Rebar trong view hiện hành và bật Unobscured. |
| Edit | Ẩn Rebar | Ẩn toàn bộ Rebar đang hiển thị trong view hiện hành. |
| Edit | Lọc Rebar | Lọc và chọn toàn bộ Structural Rebar trong view hiện hành. |
| Edit | Select Rebar | Chọn toàn bộ Rebar đang thấy trong view hiện hành. |
| Edit | Quét Chọn Rebar | Quét vùng để chọn Rebar, Rebar In System và Area Reinforcement. |
| Edit | Bỏ Tick Dai Xoan | Bỏ tick tham biến TS_IsDaiXoan cho toàn bộ Structural Rebar trong project. |
| Edit | Rebar Hook | Quản lý chiều dài Hook Type và kiểm tra hoặc đổi hook trên Rebar. |
| Edit | Host Level Rebar | Thống kê và cập nhật Host Level cho Rebar. |
| Edit | Side Coffa | Tô vật liệu cho các mặt coffa theo workflow AotuPaintFramework. |
| Edit | Processing Framework | Gán TS_SoCauKien cho Equipment theo các mặt phẳng tham chiếu được pick. |
| Edit | Detail Item | Lọc Detail Item toàn dự án theo tham biến và chọn nhanh phần tử. |
| Edit | Check Rebar | Phân loại Rebar theo đường kính. |
| Architect | Tính Gờ Chỉ | Tính diện tích profile, chiều dài gờ chỉ và xuất dữ liệu. |
| Architect | Xử Lý Excel | Load Excel, chọn sheet, xem trước và xử lý dữ liệu trùng. |

Đã build 65 module và 5 DLL suite, kiểm tra 75 command bindings, 25 kiểm tra cách ly nạp Detail Item và 135 kiểm tra menu/layout. Chưa xác minh giao diện trực tiếp trong Revit ở lần chỉnh này. Source C# giữ trong repo Private. Các bản [3.1.0](releases/3.1.0.md) và [preview 3.0.0](releases/3.0.0.md) được giữ làm lịch sử.
