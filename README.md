# NhapDiem

Ứng dụng desktop hỗ trợ giảng viên / trợ giảng **đọc tự động MSSV, Họ tên và Điểm chữ viết tay** từ ảnh chụp bài thi (hỗ trợ trực tiếp ảnh iPhone `.heic` và gửi ảnh nhanh từ điện thoại qua mã QR) rồi ghi điểm vào file Excel nhiều sheet **hoàn toàn offline**, không cần cài đặt thêm môi trường hay tải thêm model.

> **Tác giả:** **Phu&Ly**  
> **Support bởi:** **Antigravity**

---

## 1. Tải về (Releases)

Tải phiên bản mới nhất tại trang [**Releases**](https://github.com/ponmay/NhapDiem/releases/latest):

| Nền tảng | Tệp tải về | Trạng thái | Ghi chú |
| :--- | :--- | :---: | :--- |
| **Windows 10 / 11 (64-bit)** | `NhapDiem-Windows-x64-beta.exe` | **Beta (Unstable nhẹ)** | 1 file `.exe` duy nhất (~185 MB). Chạy trực tiếp trên cả máy CPU lẫn GPU, không cần cài Python/Conda. Đã thử nghiệm thực tế trên Windows nhưng vẫn đang hoàn thiện thêm. |
| **macOS Apple Silicon (M1–M4)** | `NhapDiem-macOS-arm64-unstable.dmg` | **Unstable** | Bản port thử nghiệm cho macOS (chưa test trực tiếp trên máy Mac). Xem mục lưu ý Gatekeeper bên dưới trước khi mở lần đầu. |

---

## 2. Tính năng nổi bật

- **Nhận ảnh trực tiếp từ điện thoại qua mã QR (Wi-Fi nội bộ):** Bấm **`📱 Quét QR ĐT`** ngay ở Bước 1 → mở Camera iPhone/Android quét mã QR → chọn 1 phát 30–100 ảnh `.heic`/`.jpg` gốc từ thư viện hoặc chụp trực tiếp từng bài để bắn thẳng vào ứng dụng mà không cần cáp, không cần cài app ngoài và không bị nén mờ chữ.
- **Nạp dữ liệu linh hoạt:** Kéo thả hoặc bấm `Browse...` để chọn thư mục ảnh, file `.zip`, ảnh iPhone **`.heic` / `.heif`**, `.jpg`, `.png`, hoặc dán link Google Drive / Google Sheets (tự động nạp ngay sau khi dán).
- **Đọc Excel nhiều sheet tự động:** Đọc toàn bộ các sheet trong file `.xlsx`, `.xlsm`, `.xls`, `.csv`. Cho phép bấm trực tiếp vào ô trên bảng để chọn cột **MSSV**, **Họ tên** (hỗ trợ cả trường hợp tách cột `Họ lót` và `Tên`), và **Cột Điểm**; tự đồng bộ sang các sheet còn lại.
- **Thích ứng mọi mẫu đề thi:** Hiện trước 1 ảnh mẫu để khoanh 3 vùng (`MSSV`, `Họ tên`, `Điểm`) và cho phép lưu thành mẫu form dùng lại cho những đợt chấm sau.
- **Tự căn chỉnh ảnh chụp lệch/nghiêng:** Khi chụp tay bị xoay góc hoặc xê dịch tờ giấy, ứng dụng tự căn chỉnh theo bố cục khung đề và vùng chữ in xung quanh trước khi cắt ô.
- **Đọc chữ viết tay tiếng Việt Offline tích hợp sẵn:** Đóng gói sẵn bộ nhận diện chữ viết tay tiếng Việt (`VietOCR ONNX`) ngay trong file ứng dụng — chạy nhẹ trên CPU (~350–450 MB RAM), không cần mạng và không cần cài đặt thêm gì.
- **Khớp ưu tiên theo MSSV trước:**
  - Ưu tiên đối chiếu **MSSV** trên toàn bộ các sheet.
  - Tự phát hiện sinh viên viết nhầm đảo vị trí giữa ô **MSSV ↔ Họ tên**.
  - Khi MSSV viết quá khó nhìn, tự liệt kê các sinh viên có khả năng dựa theo **Họ tên** để chọn nhanh 1 chạm.
  - Phân màu trực quan: **🟢 Xanh** (đã khớp MSSV) và **🔴 Đỏ** (nghi ngờ đọc sai MSSV, cần kiểm tra).
- **Lưu file an toàn, giữ nguyên định dạng gốc:**
  - Mặc định tạo **file Excel điểm mới ngay trong cùng thư mục** file Excel gốc (không bao giờ làm hỏng file gốc) và giữ nguyên 100% font chữ, màu nền, viền bảng, ô gộp (`Merge`) và công thức Excel.
  - Hỗ trợ xuất thêm **File ảnh kiểm chứng** chứa bảng đối chiếu kèm **3 ảnh cắt phóng to (MSSV, Họ tên, Điểm)** đặt sẵn trong 3 ô cạnh nhau để hậu kiểm nhanh.

---

## 3. Hướng dẫn sử dụng nhanh (3 bước)

### Bước 1: Nạp ảnh bài thi & Chọn cột Excel
1. **Chọn kho ảnh bài thi** (chọn 1 trong 3 cách):
   - **Cách nhanh nhất từ điện thoại:** Bấm **`📱 Quét QR ĐT`** → mở Camera trên iPhone/Android quét mã QR hiện trên màn hình → chọn nhiều ảnh từ Thư viện (hoặc chụp trực tiếp) → bấm **`Hoàn tất & Nạp vào app`**. *(Điện thoại và máy tính dùng chung Wi-Fi; nếu Wi-Fi trường chặn mạng nội bộ thì bật Hotspot điện thoại cho máy tính bắt 30 giây là bắn ảnh siêu nhanh.)*
   - **Từ máy tính:** Kéo thả thư mục chứa ảnh (hoặc file `.zip`, ảnh `.heic`/`.jpg`), hoặc bấm **`Browse...`**.
   - **Từ Google Drive:** Dán trực tiếp link thư mục Google Drive vào ô nhập (tự nạp).
2. **Chọn file Excel danh sách lớp:** Kéo thả file `.xlsx`/`.xlsm`/`.xls`/`.csv`, bấm **`Browse...`**, hoặc dán link Google Sheets.
3. **Kiểm tra cột trên bảng Excel:** Ứng dụng tự nhận diện cột `MSSV`, `Họ tên`, `Cột Điểm` và dòng bắt đầu trên **tất cả các sheet**. Nếu muốn đổi cột ghi điểm hoặc chọn lại cột khác, bấm chế độ chọn tương ứng rồi **bấm trực tiếp vào 1 ô bất kỳ trên bảng xem trước**.
4. Bấm **`Bước tiếp theo →`**.

### Bước 2: Khoanh vùng mẫu đề thi
1. Trên ảnh bài thi mẫu đầu tiên, chọn lần lượt 3 nút (hoặc bấm phím tắt **`1`**, **`2`**, **`3`**):
   - **Phím `1` (Xanh dương):** Kéo khung bao quanh vùng viết **MSSV**.
   - **Phím `2` (Xanh lá):** Kéo khung bao quanh vùng viết **Họ tên**.
   - **Phím `3` (Cam):** Kéo khung bao quanh ô ghi **Điểm**.
2. Có thể lăn chuột để phóng to/thu nhỏ, giữ chuột phải để kéo ảnh, hoặc bấm **`Xoay 90°`** nếu ảnh bị xoay ngược.
3. *(Tùy chọn)* Bấm **`Lưu mẫu`** nếu form đề này sẽ dùng lại cho các lớp khác.
4. Bấm **`Bắt đầu Nhập Điểm →`**.

### Bước 3: Kiểm tra kết quả & Xuất file Excel
1. Ngay khi sang Bước 3, ứng dụng **tự động quét toàn bộ ảnh và đối chiếu toàn bộ sheet Excel**:
   - **🟢 Bài màu xanh:** Đã khớp MSSV thành công và tự điền điểm đọc được.
   - **🔴 Bài màu đỏ:** MSSV đọc chưa khớp danh sách lớp — bấm lọc **`🔴 Bài lỗi`** hoặc nút **`Bài lỗi tiếp (Enter)`** để xử lý nhanh.
2. **Sửa nhanh trực tiếp:**
   - Ngay dưới 3 ảnh cắt phóng to (`Vùng MSSV`, `Vùng Họ tên`, `Vùng Điểm`) có sẵn ô chữ để **sửa trực tiếp MSSV hoặc Điểm** (gõ là tự cập nhật ngay, không cần bấm xác nhận lại).
   - Nếu MSSV bị mờ, chọn nhanh đúng sinh viên từ danh sách gợi ý theo tên ở cột bên phải.
3. **Lưu file Excel (Nút `Lưu file điểm` góc trên bên phải):**
   - **Bấm trực tiếp nút chính (`Ctrl + S`):** Lưu **file điểm mới** cùng thư mục với file Excel gốc, giữ nguyên 100% định dạng gốc.
   - **Bấm mũi tên `▾` cạnh nút Lưu** để chọn các chế độ nâng cao:
     1. **Lưu file điểm (cùng thư mục gốc)** *(Mặc định)*
     2. **Save As... (chọn thư mục lưu khác)**
     3. **Lưu 2 file: File điểm + File kèm 3 ảnh cắt kiểm chứng** *(cùng thư mục gốc)*
     4. **Save As 2 file... (chọn thư mục khác)**
     5. **Chỉ xuất file kèm ảnh kiểm chứng**

---

## 4. Phím tắt hữu ích

| Phím tắt | Chức năng |
| :--- | :--- |
| `1` / `2` / `3` | Chọn nhanh bút khoanh vùng **MSSV / Họ tên / Điểm** ở Bước 2 |
| `Ctrl + S` | Lưu file Excel điểm theo chế độ mặc định |
| `Enter` | Chuyển nhanh sang bài lỗi tiếp theo (hoặc bài kế tiếp) ở Bước 3 |

---

## 5. Lưu ý khi mở lần đầu

### Trên Windows — Bản `Beta (Unstable nhẹ)`
Vì file `.exe` được đóng gói độc lập và chưa mua chứng chỉ ký số thương mại, lần mở đầu tiên Windows Defender SmartScreen có thể hiện cảnh báo màu xanh:
- Bấm **`More info` (Thông tin thêm)** → chọn **`Run anyway` (Vẫn chạy)**.
- Khi bấm **`📱 Quét QR ĐT`** lần đầu, nếu Windows Firewall hỏi cấp quyền mạng nội bộ thì chọn **`Allow` / Cho phép**.
- File không tạo rác trên Desktop; cấu hình và mẫu đề được lưu gọn trong `%LOCALAPPDATA%\NhapDiem`.

### Trên macOS — Bản `Unstable` (Apple Silicon)
Bản macOS hiện đang ở trạng thái **Unstable (thử nghiệm)** và chưa qua Apple Notarization:
1. Mở file `NhapDiem-macOS-arm64-unstable.dmg` và kéo **`NhapDiem.app`** vào thư mục **`Applications`**.
2. Nếu macOS báo *"app is damaged / cannot be opened because the developer cannot be verified"*, mở **Terminal** và chạy lệnh sau 1 lần duy nhất:
   ```bash
   xattr -cr /Applications/NhapDiem.app
   ```
3. Mở lại ứng dụng từ `Applications`. Nếu gặp lỗi trên Windows hoặc macOS, vui lòng phản hồi qua mục **Issues** trên kho lưu trữ này.

---

## 6. Ghi nhận

- **Tác giả:** **Phu&Ly**
- **Support bởi:** **Antigravity**
- Tích hợp mô hình nhận diện chữ viết tay tiếng Việt mã nguồn mở (`VietOCR ONNX`, giấy phép Apache-2.0).
