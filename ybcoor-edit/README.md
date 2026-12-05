# YBCOOR Edit 3.0.0 — Revit 2025 (preview)

18 chức năng API từ bộ IDD được đăng ký tại **tab YBCOOR → group Edit**. Chỉ một launcher được đăng ký; các DLL xử lý lệnh được giữ từ bộ cài lưu trữ.

- [Tải bộ cài ZIP](https://github.com/yang-ccode/YBCOOR-Updates/releases/download/ybcoor-edit-v3.0.0/YBCOOR_Edit_3.0.0_Revit2025.zip) — giải nén toàn bộ rồi chạy `YBCOOR_Edit_Setup_3.0.0.exe`.
- [Release notes](releases/3.0.0.md)
- [Hướng dẫn tiếng Việt offline](HUONG_DAN.html)
- [Danh mục tool và checksum](catalog.json)

Yêu cầu Windows x64, Revit 2025 và .NET Desktop Runtime 8. Đóng Revit trước khi cài; mở lại để thấy **YBCOOR / Edit**. Bộ cài theo tài khoản hiện tại, có sao lưu manifest và vô hiệu các đăng ký IDD cũ được nhận diện. YBCOOR Revit với ID riêng và các add-in không liên quan được giữ nguyên. Đăng ký legacy trong ProgramData cần quản lý riêng nếu còn gây nút trùng.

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

Đã kiểm tra 18 command bindings, 36 icon nhỏ/lớn và 15 kiểm tra bộ cài trong sandbox. Launcher và bộ cài đã build; chưa live-test lại các lệnh trong Revit. Đây là preview cài thủ công, không thay feed stable YBCOOR/ADG/CRG. Source C# giữ riêng, không đưa vào repo Updates.
