# NhapDiem

Ứng dụng đọc MSSV, Họ tên, Điểm viết tay từ ảnh chụp bài thi và ghi điểm vào file Excel nhiều sheet (chạy offline).

**Tác giả:** Phu&Ly — **Support bởi:** Antigravity

---

## Tải về

Tải tại [Releases](https://github.com/ponmay/NhapDiem/releases/latest):

| Nền tảng | Tệp | Trạng thái |
| :--- | :--- | :---: |
| Windows 10/11 (64-bit) | `NhapDiem-Windows-x64-beta.exe` | Beta (Unstable nhẹ) |
| macOS Apple Silicon (M1–M4) | `NhapDiem-macOS-arm64-unstable.dmg` | Unstable |

---

## Hướng dẫn sử dụng

### Bước 1: Nạp ảnh bài thi & Chọn cột Excel
1. **Nạp ảnh** (hỗ trợ `.heic`, `.jpg`, `.png`, thư mục, `.zip`, Google Drive):
   - Từ máy tính: kéo thả vào ô hoặc bấm **`Browse...`**.
   - Từ điện thoại qua Wi-Fi: bấm **`Quét QR ĐT`** → quét mã QR bằng Camera điện thoại → chọn ảnh → bấm **`Nạp vào app`**.
     - *Lưu ý iPhone:* Nếu chọn trên 20 ảnh bị lâu khi bấm dấu tick trên màn hình chọn ảnh, bấm nút **`(...)`** ở góc dưới → **`Định dạng`** → **`Hiện tại`** (hoặc gửi từng đợt 15–20 ảnh).
   - Từ Google Drive: dán link thư mục vào ô nhập.
2. **Nạp file Excel** (`.xlsx`, `.xlsm`, `.xls`, `.csv` hoặc link Google Sheets): kéo thả hoặc bấm **`Browse...`**.
3. **Chọn cột:** Ứng dụng tự nhận diện cột `MSSV`, `Họ tên`, `Điểm` trên tất cả các sheet. Để đổi cột, chọn loại cột rồi bấm trực tiếp vào một ô bất kỳ trên bảng xem trước.
4. Bấm **`Bước tiếp theo →`**.

### Bước 2: Khoanh vùng mẫu đề
1. Chọn lần lượt 3 vùng trên 1 ảnh mẫu (phím tắt **`1`** MSSV, **`2`** Họ tên, **`3`** Điểm) rồi kéo khung trên ảnh.
2. Có thể bấm **`Xoay 90°`** nếu ảnh bị ngược, hoặc **`Lưu mẫu`** để dùng lại cho form đề giống nhau.
3. Bấm **`Bắt đầu Nhập Điểm →`**.

### Bước 3: Kiểm tra & Lưu file Excel
1. Ứng dụng tự quét toàn bộ ảnh và đối chiếu trên mọi sheet:
   - **Xanh:** đã khớp MSSV.
   - **Đỏ:** chưa khớp MSSV (bấm **`Bài lỗi tiếp`** hoặc lọc bài lỗi để kiểm tra).
2. Dùng ô tìm kiếm ở góc trên danh sách bên trái để tìm nhanh bài theo **MSSV**, **Họ tên** (không dấu) hoặc **`#STT`**.
3. Sửa trực tiếp **MSSV** hoặc **Điểm** ngay bên dưới 3 ảnh cắt phóng to; nếu MSSV mờ, chọn sinh viên từ danh sách gợi ý theo tên bên phải.
4. Bấm **`Lưu điểm (Ctrl+S)`** để tạo file Excel điểm mới cùng thư mục gốc (giữ nguyên định dạng/công thức gốc). Bấm mũi tên **`▾`** cạnh nút Lưu để chọn **`Save As...`** hoặc xuất kèm **File ảnh kiểm chứng** (nhúng 3 ảnh cắt MSSV, Họ tên, Điểm).

---

## Lưu ý khi mở lần đầu

- **Windows:** Nếu hiện cảnh báo SmartScreen, bấm **`More info`** → **`Run anyway`**. Nếu Windows Firewall hỏi khi dùng QR, chọn **`Allow`**.
- **macOS (Unstable):** Mở `.dmg`, kéo `NhapDiem.app` vào `Applications`. Nếu hệ thống chặn mở, chạy 1 lần trong Terminal:
  ```bash
  xattr -cr /Applications/NhapDiem.app
  ```
