# BimBeamGrid (Auto Beam Dim) — AutoCAD (đang phát triển)

Add-in AutoCAD đọc dầm trong bản vẽ kết cấu, đo nhịp và gối, hiển thị lên Grid và hỗ trợ đối chiếu, ghi khối lượng thép dầm vào Excel. Ribbon **YBCOOR** có 2 nút.

**Trạng thái: chưa phát hành.** Chưa có bộ cài và chưa có feed cập nhật cho tool này. Thư mục này chỉ đăng ký tool và theo dõi tiến độ.

| Mục | Trạng thái |
|---|---|
| Bản gốc | v0.6.2 (`BimBeamGrid.dll` SHA-256 `778C5161…14342B78`): đo mặt gối bằng giao cắt hình học, quy tắc dầm đỡ dầm |
| Bản đang phát triển | v0.6.3 (SHA-256 `934A56BB…`): thêm sửa Zoom CAD, danh sách dầm thiếu DIM gối, xử lý file Excel bị khóa |
| Hồi quy tự động (Core Console 2022, 2023) | ĐẠT trên SH7 và SH7-C1 |
| RulesDryRun đầy đủ (Core 2022, giới hạn 900 s, 20/12/2026) | ĐẠT trên SH7 và SH7-C1: cả 4 lượt hoàn tất; kết quả v0.6.3 trùng từng byte v0.6.2. SH7 790,985 s (v0.6.2: 863,859 s); SH7-C1 381,125 s (v0.6.2: 373,109 s). Mỗi bản đo 1 lượt, không phải benchmark |
| UI v0.6.3 | Chưa kiểm (đã có bản sao _TEST và hướng dẫn, chờ Yang kiểm tay) |
| Tự động tạo DIM | **Chưa sẵn sàng sản xuất.** Mọi DIM Auto ở trạng thái CHECK, cần người xác nhận |
| Tự động ghi Excel | **Chưa sẵn sàng sản xuất.** Hiện chỉ chạy thử (dry-run), không ghi giá trị |

Nhánh v0.5.2 đã dừng; các sửa của nó đã chuyển sang v0.6.3.

## Việc còn lại

| ID | Việc |
|---|---|
| UI | Kiểm UI tay trên AutoCAD cho Zoom, danh sách thiếu DIM gối, Excel bị khóa |
| SPEED | RulesDryRun chậm: ~99% thời gian nằm ở đoạn đọc Excel, ghép dòng và áp quy tắc; chưa tách được bước nào chậm nhất vì DLL không có timer riêng |
| BEAM-ON-BEAM | Hoàn thiện quy tắc dầm đỡ dầm và các điểm chưa định nghĩa trong hợp đồng quy tắc |

Danh mục máy đọc: [catalog.json](catalog.json). Source C# giữ riêng, không đưa vào repo Updates.
