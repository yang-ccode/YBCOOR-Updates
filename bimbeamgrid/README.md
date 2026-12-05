# BimBeamGrid (Auto Beam Dim) — AutoCAD (đang phát triển)

Add-in AutoCAD đọc dầm trong bản vẽ kết cấu, đo nhịp và gối, hiển thị lên Grid và hỗ trợ đối chiếu, ghi khối lượng thép dầm vào Excel. Ribbon **YBCOOR** có 2 nút.

**Trạng thái: chưa phát hành.** Chưa có bộ cài và chưa có feed cập nhật cho tool này. Thư mục này chỉ đăng ký tool và theo dõi tiến độ.

| Mục | Trạng thái |
|---|---|
| Baseline | v0.5.1 (`BimBeamGrid.dll` SHA-256 `223419231D8E…C4E2D2CA`) |
| UI trên AutoCAD 2022 | ĐẠT, chủ tool kiểm tra tay |
| Hồi quy tự động (Core Console 2022, 2023) | ĐẠT |
| Tự động tạo DIM | **Chưa sẵn sàng sản xuất.** Mọi DIM Auto ở trạng thái CHECK, cần người xác nhận |
| Tự động ghi Excel | **Chưa sẵn sàng sản xuất.** Chỉ ghi sau khi chọn Thứ tự Y, xem trước và xác nhận; không ghi đè file gốc |

## Việc đang làm cho v0.5.2

| ID | Việc |
|---|---|
| T1 | Đo mặt gối tại cao độ mép dầm thay cho khung bao cột (cột vẽ lệch gây sai vài mm) |
| T2 | Sửa Zoom CAD để tâm khung nhìn nằm đúng vào DIM được chọn |
| T3 | Liệt kê dầm thiếu DIM gối để người dùng bổ sung; không tự suy giá trị |
| T4 | Luồng Excel và test tự động chịu được file đang bị khóa (OneDrive, Excel đang mở) |
| T5 | Chạy thử trên ít nhất một mẫu nhà khác, ghi thời gian quét và tỷ lệ OK/CHECK/BLOCKED |

Danh mục máy đọc: [catalog.json](catalog.json). Source C# giữ riêng, không đưa vào repo Updates. Khi một bản được duyệt phát hành, bộ cài ZIP và release notes sẽ được thêm theo cùng cách với các tool khác.
