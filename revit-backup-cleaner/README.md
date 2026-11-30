# Revit Backup Cleaner 1.0.0

Tool Windows 64-bit để xem trước, chọn và dọn các file backup Revit dạng `TênModel.0001.rvt`, `TênModel.0002.rvt`… Giao diện tiếng Việt, chạy độc lập, không cần cài Revit hoặc .NET.

## Tải và chạy

1. [Tải RevitBackupCleaner-win-x64.zip](https://github.com/yang-ccode/YBCOOR-Updates/releases/download/revit-backup-cleaner-v1.0.0/RevitBackupCleaner-win-x64.zip).
2. Giải nén **toàn bộ** ZIP vào một folder riêng.
3. Mở `RevitBackupCleaner.exe` trong folder vừa giải nén. Giữ các file đi kèm cạnh EXE.

[Trang phát hành](https://github.com/yang-ccode/YBCOOR-Updates/releases/tag/revit-backup-cleaner-v1.0.0) có file SHA-256 để đối chiếu gói tải về.

## Dọn backup

1. Chọn folder chứa model. Hỗ trợ folder cục bộ, ổ mạng và đường dẫn UNC.
2. Chọn **Quét cả folder con** nếu cần, sau đó bấm **Quét folder**.
3. Kiểm tra danh sách. Có thể giữ 0–3 backup mới nhất cho mỗi model và chỉ dọn file cũ hơn 1, 7 hoặc 30 ngày.
4. Đánh dấu các file cần dọn.
5. Chọn cách dọn, bấm **Dọn file đã chọn**, kiểm tra số file và đường dẫn rồi xác nhận.

Tool chỉ nhận diện tên kết thúc bằng dấu chấm, đúng bốn chữ số và `.rvt`, không phân biệt hoa/thường. File thiếu model chính cùng tên trong cùng folder được hiển thị nhưng không được chọn để dọn. Quy ước tên không xác minh nội dung model; hãy kiểm tra danh sách trước khi xác nhận.

## Cách ly và phục hồi

**Chuyển vào folder cách ly** là chế độ mặc định. Các file được chuyển vào:

```text
[Folder đã chọn]/_RevitBackupCleanup/[thời điểm]_[mã]/
    manifest.json
    files/...
```

Tool giữ cấu trúc folder tương đối và ghi nhật ký trước khi di chuyển từng file. Chuyển trên cùng ổ giúp folder gọn hơn nhưng chưa giải phóng dung lượng.

Để phục hồi, bấm **Phục hồi từ nhật ký…**, chọn `manifest.json` của lần dọn cần phục hồi rồi xác nhận. Tool không ghi đè file đã có ở vị trí gốc. Giữ nguyên folder cách ly cùng nhật ký cho đến khi phục hồi xong.

**Xóa vĩnh viễn** có bước xác nhận riêng và không thể phục hồi bằng tool. Nhật ký chỉ ghi nhận đường dẫn và trạng thái xử lý.

## Xử lý file và lỗi

- Không quét vào folder con `_RevitBackupCleanup` hoặc có tên kết thúc bằng `_backup`.
- Không đi theo junction hoặc symbolic link; không xử lý file reparse point.
- Kiểm tra lại model chính, dung lượng và thời điểm sửa backup trước khi dọn. File đã thay đổi từ lúc quét sẽ bị bỏ qua.
- File bị khóa hoặc thiếu quyền được bỏ qua và ghi lý do trong nhật ký. Không đóng Revit hay cưỡng chế mở khóa.
- Nút **Hủy tác vụ** dừng sau thao tác file hiện tại. Ổ mạng mất kết nối có thể cần thời gian chờ từ Windows.
- Cần quét lại sau mỗi lần dọn hoặc thay đổi phạm vi.
- Tool không mở, sửa nội dung model hoặc xử lý backup worksharing.

## Kiểm tra bản phát hành

Bản 1.0.0 đã qua 22 kiểm tra trên file mẫu: nhận diện tên, quét folder con, giữ backup, lọc tuổi, cách ly/phục hồi, chống ghi đè, file thay đổi, file bị khóa, hủy, xóa, xử lý tiếp sau lỗi và kiểm tra nhật ký. Giao diện đã được kiểm tra khởi tạo, quét, chọn file, lọc và vô hiệu hóa danh sách khi đổi folder.

Chưa kiểm thử trên model thật hoặc ổ mạng dự án. Tool này chạy độc lập và không tham gia các kênh cập nhật Revit đã ký của repo.
