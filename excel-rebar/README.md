# Excel Rebar 1.0.0-preview.1 — Revit 2025

Đọc thông tin cột Revit, xem trước và ghi vào mẫu Excel `Data!A16:G`. Có lọc parameter sau khi quét, highlight theo dòng và đối chiếu hình học dầm trước join/cắt.

## Tải và cài

1. [Tải bộ cài ExcelRebar-Setup-1.0.0-preview.1-Revit2025.exe](https://github.com/yang-ccode/YBCOOR-Updates/releases/download/excel-rebar-v1.0.0-preview.1/ExcelRebar-Setup-1.0.0-preview.1-Revit2025.exe).
2. Chạy bộ cài cho tài khoản hiện tại, không cần quyền quản trị hay .NET SDK.
3. Lưu công việc và mở lại Revit để nạp add-in.
4. Vào **YBCOOR → Schudules → Xuất cột Excel**. Nút có icon cột, mũi tên và bảng Excel. Tên group `Schudules` giữ đúng theo quy ước được yêu cầu.

[Trang phát hành](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/excel-rebar-v1.0.0-preview.1) có bản ZIP cùng file `SHA256SUMS.txt`. Bộ cài và DLL chưa ký Authenticode. Gỡ tại Windows Settings → Apps → YBCOOR Excel Rebar.

Đây là add-in cài riêng cho **Revit 2025, Windows x64**, chưa tích hợp vào kênh Check Updates đã ký của YBCOOR Suite. Không thay đổi các stable feed hiện có.

## Thao tác

- **Quét chọn cột trong Revit:** luôn ẩn form để kéo khung; hoàn tất hoặc Esc thì hiện lại.
- **Đọc phạm vi view/model:** đọc tự động theo phạm vi đã chọn, không mở chọn khung.
- **Xem trước:** hiện cả dòng thiếu dữ liệu và lỗi, không âm thầm loại cột lỗi.
- **Highlight:** chọn dòng để chọn tất cả cột trong nhóm; Ctrl/Shift chọn nhiều dòng. Không đổi màu view hay sửa parameter.
- **Lọc Parameter → Mapping Parameter:** chọn parameter Instance/Type, điều kiện và giá trị rồi Thêm / Áp dụng. Nhiều điều kiện kết hợp AND. Số CK và dữ liệu xuất tính lại sau lọc. Bỏ lọc khôi phục tập đã đọc.
- **Xuất:** chọn file mẫu, đóng file Excel đích rồi ghi. Tool tạo backup cùng thư mục; không kèm file mẫu hoặc dữ liệu dự án trong gói.

## Mapping Excel

| Cột | Nguồn |
|---|---|
| A — Tầng | `TS_KhuVuc1` instance |
| B — Tên | `TS_TenCauKien` instance |
| C — B | Type `Width;width;b;B` |
| D — H | Type `Height;height;h;H` |
| E — Số CK | Đếm instance cùng nhóm A/B/C/D/F/G |
| F — Chiều cao cột | Instance `Length;Lenght;Height` |
| G — Chiều cao dầm đầu cột | Chiều cao type lớn nhất của các dầm giao vùng đầu cột |

Parameter mapping chỉnh được trên form; tên thay thế phân cách bằng `;`. Kích thước đổi sang mm và làm tròn 0,1 mm. Tầng/tên trống hoặc kích thước bắt buộc thiếu sẽ chặn xuất.

## Giới hạn và kiểm chứng

- Chỉ đọc model host; chưa hỗ trợ Revit link hoặc cột đỉnh xiên.
- Dầm được đối chiếu bằng hình học hiện tại và hình học gốc trước join/cắt. Cột Nhận diện dầm ghi ID và nguồn; cần kiểm tra nếu dầm đã chủ ý bị cắt bỏ ở cột.
- Hỗ trợ `.xlsx/.xlsm`, không cần Excel COM. Chỉ ghi A:G từ dòng 16; giữ dữ liệu H trở đi theo dòng cũ, không tự ghép dữ liệu thép khi nhóm/thứ tự thay đổi. Cần đối chiếu lại sau xuất.
- Không chèn/xóa dòng hoặc tự tạo style/công thức cho vùng vượt mẫu. Công thức tính lại khi mở Excel.
- Build thành công và qua 35 kiểm thử logic/UI, gồm tách thao tác quét/đọc, xử lý hủy/lỗi, lọc trước gộp nhóm và highlight đủ ID. Bộ cài đã thử cài/gỡ trong thư mục kiểm thử, kiểm tra manifest và checksum DLL. Chưa xác minh đầu-cuối hình học trước join và highlight trong Revit ở bản phát hành này.

Repo công khai chỉ chứa bản biên dịch và hướng dẫn; source Revit C# giữ riêng.
