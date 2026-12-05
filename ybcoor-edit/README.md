# YBCOOR Edit 3.1.0 — Revit 2022–2026

18 chức năng API từ bộ IDD được đăng ký tại **tab YBCOOR → group Edit**, tích hợp trong **YBCOOR 4.6.1**.

Trong Revit, chọn **YBCOOR → Updates → Check Updates**, cập nhật và đóng/mở lại Revit theo thông báo. Bộ cài chung tự chọn DLL đúng năm và đăng ký Edit; không cần chạy EXE Edit riêng hoặc chép manifest thủ công.

- [Bộ cài YBCOOR 4.6.1](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/v4.6.1)
- [Hướng dẫn tiếng Việt](HUONG_DAN.html)
- [Danh mục và checksum](catalog.json)
- [Thay đổi Edit 3.1.0](releases/3.1.0.md)

Máy chưa có YBCOOR: tải ZIP suite, giải nén toàn bộ rồi chạy bộ cài trong gói. Revit 2022–2024 dùng .NET Framework 4.8; Revit 2025–2026 dùng .NET 8. Bộ cài giữ các thành phần hiện có của suite và sao lưu/vô hiệu các đăng ký IDD cũ được nhận diện trong thư mục add-in của tài khoản hiện tại. Đăng ký legacy trong ProgramData cần quản lý riêng nếu còn gây nút trùng.

| Tool | Phạm vi |
|---|---|
| Bo Tru Rebar | Vẽ thép bổ trụ từ Structural Framing theo bảng W/H. |
| Lanh To Rebar | Vẽ thép lanh tô theo kích thước và rule cấu tạo. |
| Rebar Foundation | Vẽ thép móng từ các Structural Foundation được chọn. |
| Tô Đầu Dầm | Tô màu hai mặt đầu dầm giao cắt. |
| Hiện Rebar | Hiển thị Rebar trong view hiện hành và bật Unobscured. |
| Ẩn Rebar | Ẩn toàn bộ Rebar đang hiển thị trong view hiện hành. |
| Lọc Rebar | Lọc và chọn toàn bộ Structural Rebar trong view hiện hành. |
| Select Rebar | Chọn toàn bộ Rebar đang thấy trong view hiện hành. |
| Quét Chọn Rebar | Quét vùng để chọn Rebar, Rebar In System và Area Reinforcement. |
| Bỏ Tick Dai Xoan | Bỏ tick tham biến TS_IsDaiXoan cho toàn bộ Structural Rebar trong project. |
| Rebar Hook | Quản lý chiều dài Hook Type và kiểm tra hoặc đổi hook trên Rebar. |
| Host Level Rebar | Thống kê và cập nhật Host Level cho Rebar. |
| Side Coffa | Tô vật liệu cho các mặt coffa theo workflow AotuPaintFramework. |
| Processing Framework | Gán TS_SoCauKien cho Equipment theo các mặt phẳng tham chiếu được pick. |
| Detail Item | Lọc Detail Item toàn dự án theo tham biến và chọn nhanh phần tử. |
| Check Rebar | Phân loại Rebar theo đường kính. |
| Tính Gờ Chỉ | Tính diện tích profile, chiều dài gờ chỉ và xuất dữ liệu. |
| Xử Lý Excel | Load Excel, chọn sheet, xem trước và xử lý dữ liệu trùng. |

Trong ảnh bộ cũ, Tô Đầu Dầm xuất hiện hai lần cho cùng chức năng; danh mục chỉ tính một lần.

Đã build 65 module và 5 DLL suite, kiểm tra 90 command bindings, 180 icon nhỏ/lớn, 37 kiểm tra component và 222 kiểm tra nâng cấp 4.6.0 → 4.6.1 trong sandbox. Chưa live-test lại 18 lệnh trên mô hình Revit ở cả năm phiên bản. Source C# giữ trong repo Private.

Bản [preview 3.0.0 cho Revit 2025](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/ybcoor-edit-v3.0.0) được lưu làm lịch sử. Bộ cài chung tự nâng Edit 3.0.0 lên 3.1.0.
