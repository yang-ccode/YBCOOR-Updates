# BimBeamGrid (Auto Beam Dim) — AutoCAD (đang phát triển)

Add-in AutoCAD đọc dầm trong bản vẽ kết cấu, đo nhịp và gối, hiển thị lên Grid và hỗ trợ đối chiếu, ghi khối lượng thép dầm vào Excel. Ribbon **YBCOOR** có 3 nút: Auto Beam Dim, BIM Beam Grid, Quét dầm.

**Trạng thái: chưa phát hành.** Chưa có bộ cài và chưa có feed cập nhật cho tool này. Thư mục này chỉ đăng ký tool và theo dõi tiến độ.

| Mục | Trạng thái |
|---|---|
| Bản gốc | v0.6.2 (`BimBeamGrid.dll` SHA-256 `778C5161…14342B78`): đo mặt gối bằng giao cắt hình học, quy tắc dầm đỡ dầm |
| Bản đang phát triển | v0.6.9 r7 (SHA-256 `2E78FE57…C5283`): không vẽ chồng lên DIM đã có, tách nhịp tại dầm đỡ, đo console, mẫu cột riêng từng tầng, chạy nhiều tầng một lượt, đặt OK nhiều dòng |
| Hồi quy tự động (Core Console 2022, 25/12/2026) | ĐẠT trên 4 bộ bản vẽ thử; kết quả trùng bản liền trước |
| Kiểm giao diện (AutoCAD 2022, 25/12/2026) | ĐẠT trên 3 bộ bản vẽ thử: chạy form, tạo DIM, quét lại, xem trước Excel |
| Tự động tạo DIM | **Chưa sẵn sàng sản xuất.** Mọi DIM Auto ở trạng thái CHECK, cần người xác nhận |
| Tự động ghi Excel | **Chưa sẵn sàng sản xuất.** Hiện chỉ chạy thử (dry-run), không ghi giá trị |

Nhánh v0.5.2 đã dừng; các sửa của nó đã chuyển sang các bản sau.

## Việc còn lại

| ID | Việc |
|---|---|
| UI | Kiểm riêng trên giao diện: Zoom, danh sách thiếu DIM gối, Excel bị khóa |
| CONSOLE | Đo console khi dầm biên lệch góc hoặc mép ngoài không rõ (hiện để CHECK/WARNING) |
| EXCEL | Rà các dòng Excel lệch với bản vẽ trước khi xét cho ghi thật |

Danh mục máy đọc: [catalog.json](catalog.json). Source C# giữ riêng, không đưa vào repo Updates.
