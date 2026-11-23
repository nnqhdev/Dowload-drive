# AGENTS.md: uni-sheet-drive-tool

Công cụ quét định kỳ 56 khóa/giáo viên từ Google Sheet & Google Drive nguồn, xóa sạch watermark bên thứ ba (`TaiLieuOnThi.Net` / `QuickPDF`), đóng dấu logo **`UNI` (`school.unizvn.com`)**, và đồng bộ cả PDF lẫn Video bài giảng lên thư mục Google Drive **`SCHOOL`** (`1KBiUmgMtLOxlK7oJRStIP63sL_WAC1AP`).

Xem hướng dẫn vận hành chi tiết, kiến trúc kỹ thuật và quy trình chuẩn (SOP) tại **[HANDOFF.md](HANDOFF.md)**.

## Đường dẫn & Cấu hình
- **Repo hiện tại:** `/Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool` (symlink tại `/Users/quochung/Project/School/uni-sheet-drive-tool`)
- **GitHub Remote:** `https://github.com/nnqhdev/Dowload-drive.git` (branch `main`)
- **Web đi kèm:** `/Users/quochung/Project/School/school.unizvn` (chứa file `.env` cung cấp `GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKENS`)
- **Port mặc định:** `http://127.0.0.1:4040`

## Nguyên tắc Bắt buộc
1. **Tài khoản đọc nguồn:** Luôn dùng **`hung264656@gmail.com`** để quét và tải file nguồn.
2. **Thư mục bỏ qua:** Tự động bỏ qua `.sheet`, Google Docs, `Z. EBOOK` / `Sách kèm khóa học`, `BONUS` / `Z. BONUS` / `🎁BONUS` / `Hướng dẫn học` / `+ Vote HS`, và video trong `0. INFO`.
3. **Quy trình đồng bộ định kỳ (`"định kỳ"` / `"tiếp"`):**
   - Đảm bảo `node server.js` đang chạy ở cổng `4040`.
   - Gọi `POST http://127.0.0.1:4040/api/sync/start` với `{"mode":"both"}`.
   - Theo dõi `GET http://127.0.0.1:4040/api/sync/status` đến khi `running: false` (`56/56` giáo viên, `errors: 0`).
   - Dọn file tạm `raw_*`, `uni_*`, `vid_*` trong `tmp/`, sau đó commit & push `data/_pdf_sync_db.json` và `data/_video_sync_db.json` lên `origin main`.
