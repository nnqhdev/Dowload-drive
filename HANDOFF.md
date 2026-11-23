# HANDOFF & HƯỚNG DẪN VẬN HÀNH: Hệ thống Đồng bộ Khóa học & Đóng dấu PDF (`UNI` -> `SCHOOL` Drive)

> Tài liệu này giúp bất kỳ phiên làm việc (session) hoặc Agent mới nào nắm bắt ngay lập tức bối cảnh dự án, kiến trúc, quy tắc bắt buộc, các lỗi kỹ thuật đã xử lý và quy trình chuẩn (SOP) khi người dùng yêu cầu **"định kỳ"**, **"update định kỳ"**, hoặc **"tiếp"**.

---

## 1. Tổng quan Dự án & Mục tiêu

Hệ thống gồm 2 dự án liên kết chặt chẽ phục vụ nền tảng học tập trực tuyến **`school.unizvn.com`**:

1. **Tool Đồng bộ & Xử lý PDF/Video (`uni-sheet-drive-tool`):**
   - **Đường dẫn thực:** [`/Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool)
   - **Symlink trong workspace:** [`/Users/quochung/Project/School/uni-sheet-drive-tool`](file:///Users/quochung/Project/School/uni-sheet-drive-tool)
   - **GitHub Repo:** `https://github.com/nnqhdev/Dowload-drive.git` (branch `main`)
   - **Cổng chạy local:** `http://127.0.0.1:4040`
   - **Nhiệm vụ:** Quét định kỳ **56 khóa/giáo viên** (9 môn học 2K9/2027) từ Master Sheet ([`data/master_sheet_2027.xlsx`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/master_sheet_2027.xlsx)) và các thư mục Google Drive nguồn -> Lọc trùng 3 tầng -> Tải PDF mới về xóa sạch 100% watermark bên thứ ba (`TaiLieuOnThi.Net`, `QuickPDF`, link ẩn `tlot.cc`), đóng dấu logo **`UNI` (`school.unizvn.com`)**, đổi tên thành `UNI <Tên file>.pdf` -> Đồng bộ cả PDF và Video bài giảng lên thư mục Google Drive đích **`SCHOOL`** (`1KBiUmgMtLOxlK7oJRStIP63sL_WAC1AP`).

2. **Nền tảng Web Học tập (`school.unizvn`):**
   - **Đường dẫn:** [`/Users/quochung/Project/School/school.unizvn`](file:///Users/quochung/Project/School/school.unizvn)
   - **GitHub Repo:** `https://github.com/nnqhdev/school.unizvn.git` (branch `main`)
   - **Tài liệu nội bộ của web:** [`/Users/quochung/Project/School/school.unizvn/AGENTS.md`](file:///Users/quochung/Project/School/school.unizvn/AGENTS.md)
   - **Liên kết OAuth:** `uni-sheet-drive-tool` đọc trực tiếp `GDRIVE_CLIENT_ID`, `GDRIVE_CLIENT_SECRET`, `GDRIVE_REFRESH_TOKENS` từ file [`.env`](file:///Users/quochung/Project/School/school.unizvn/.env) của `school.unizvn` kết hợp với `writeRefreshTokens` trong [`data/tool-config.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/tool-config.json).

---

## 2. Các Nguyên tắc & Ràng buộc BẮT BUỘC

1. **Tài khoản Google Drive nguồn (`hung264656@gmail.com`):**
   - **LUÔN LUÔN** sử dụng **`hung264656@gmail.com`** làm tài khoản đọc/quét/tải file nguồn (`ALLOWED_GDRIVE_EMAIL = 'hung264656@gmail.com'`). Rất nhiều khóa học và video bị khóa quyền chia sẻ công khai và chỉ cấp quyền xem riêng cho email này.
   - Các refresh token phụ trong `writeRefreshTokens` ([`data/tool-config.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/tool-config.json)) chỉ dùng để xoay vòng hạn mức ghi/upload (750 GB/ngày/tài khoản) khi đẩy file lên thư mục đích `SCHOOL` (`1KBiUmgMtLOxlK7oJRStIP63sL_WAC1AP`).
2. **Quy tắc lọc bỏ thư mục không đồng bộ (trong [`server.js`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/server.js)):**
   - Bỏ qua các file Google Sheet (`.sheet`), Google Docs, shortcut hỏng không có quyền đọc.
   - Bỏ qua thư mục sách/ebook: `Z. EBOOK...`, `SÁCH KÈM KHOÁ HỌC...` (`EBOOK_FOLDER_RE`).
   - Bỏ qua thư mục Bonus / Hướng dẫn học / Vote HS: `BONUS...`, `Z. BONUS...`, `🎁BONUS...`, `HƯỚNG DẪN HỌC...`, `+ VOTE HS...` (`BONUS_GUIDE_FOLDER_RE = /^(?:z\.?\s*)?(?:🎁)?\s*bonus\b|hướng\s*dẫn\s*học|\+?\s*vote\s*hs/iu`).
   - Bỏ qua các video giới thiệu nằm trong thư mục `0. INFO`.
3. **Quy tắc đặt tên & chống trùng lặp:**
   - Mọi PDF sau khi khử watermark cũ và đóng dấu phải mang tiền tố **`UNI `** (ví dụ: `UNI Bài 1.pdf`).
   - Cơ sở dữ liệu đồng bộ lưu tại [`data/_pdf_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_pdf_sync_db.json) và [`data/_video_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_video_sync_db.json) (theo cả `syncedFileIds` và `syncedNormPaths`).
   - Khi một `sourceFileId` đã từng được xử lý ở một khóa/thư mục khác (ví dụ khóa HSA và V-ACT dùng chung bài giảng), tool sẽ tự động **nhân bản nhanh (server-side copy)** từ file `UNI`/Video đã có sẵn trên `SCHOOL` Drive chỉ trong ~1–2 giây mà không cần tải hay đóng dấu lại.
4. **Quy tắc phản hồi & Subagent:**
   - Không sử dụng subagent chạy model Claude/Opus.
   - Luôn giao tiếp và báo cáo bằng tiếng Việt, đính kèm link markdown tới các file liên quan.

---

## 3. Quy trình Chuẩn (SOP) Khi Chạy Đồng bộ Định kỳ (`"định kỳ"` / `"tiếp"`)

Khi người dùng nhắn **`"định kỳ"`**, **`"update định kỳ"`**, **`"tiếp tục"`**, hoặc **`"tiếp"`**, thực hiện tuần tự 4 bước sau:

### Bước 1: Kiểm tra hoặc Khởi động Server tại cổng `4040`
Kiểm tra xem server đã chạy chưa:
```bash
curl -s http://127.0.0.1:4040/api/sync/status
```
Nếu server chưa chạy, dọn sạch các file tạm (`raw_*`, `uni_*`, `vid_*`) trong `tmp/` và khởi chạy [`server.js`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/server.js) ở chế độ background daemon:
```bash
cd /Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool && \
find tmp -maxdepth 1 \( -name "raw_*" -o -name "uni_*" -o -name "vid_*" \) -delete && \
node server.js
```

### Bước 2: Kích hoạt Đồng bộ Toàn bộ 56 Giáo viên (`mode: "both"`)
Nếu `/api/sync/status` báo `"running": false`, gọi API bắt đầu quét & đồng bộ cả PDF lẫn Video cho toàn bộ 56 khóa/giáo viên:
```bash
curl -s -X POST http://127.0.0.1:4040/api/sync/start \
  -H "Content-Type: application/json" \
  -d '{"mode":"both"}'
```
*(Mẹo: Nếu chỉ muốn chạy lại cho một danh sách giáo viên cụ thể theo ID thư mục nguồn, truyền thêm `"teacherFolderIds": ["<folderId_1>", "<folderId_2>"]`).*

### Bước 3: Theo dõi Tiến trình Tự động qua `schedule` (Cron `*/4 * * * *`)
Sử dụng công cụ `schedule` (`CronExpression: "*/4 * * * *"`) để định kỳ kiểm tra tiến độ:
```bash
curl -s http://127.0.0.1:4040/api/sync/status | python3 -c '
import sys, json
d = json.load(sys.stdin)
print("running:", d.get("running"), "currentTeacher:", d.get("currentTeacher"), "currentAction:", d.get("currentAction"))
print("progress:", d.get("progress"))
for l in d.get("logs", [])[-15:]:
    print(" ", l.get("time"), l.get("level"), l.get("msg"))
'
```
- Nếu sau khi quét xong 56/56 giáo viên (`"running": false`) mà có `errors > 0` do nghẽn mạng tạm thời ở một khóa nào đó, hãy gọi lại `/api/sync/start` với `"teacherFolderIds": ["<folderId_của_khóa_đó>"]` để quét vét nốt 100% file lỗi trước khi kết thúc.

### Bước 4: Thống kê, Commit & Push lên GitHub (`Dowload-drive`)
Sau khi hoàn tất (`running: false`, `errors: 0`):
1. Hủy lịch cron `schedule` bằng `manage_task` (`Action: "kill"`).
2. Chạy script thống kê số lượng PDF và Video mới được đồng bộ trong ngày từ [`data/_pdf_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_pdf_sync_db.json) và [`data/_video_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_video_sync_db.json) (dựa trên trường `syncedAt` trong `syncedNormPaths`).
3. Dọn file tạm trong `tmp/` và đẩy dữ liệu mới lên GitHub:
   ```bash
   cd /Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool && \
   find tmp -maxdepth 1 \( -name "raw_*" -o -name "uni_*" -o -name "vid_*" \) -delete && \
   git add server.js scripts/drive_fallback_downloader.py data/_pdf_sync_db.json data/_video_sync_db.json && \
   git commit -m "chore(sync): periodic sync <YYYY-MM-DD> 56/56 teachers (+<P> PDFs, +<V> Videos)" && \
   git push origin main
   ```
4. Báo cáo bảng tổng kết chi tiết từng khóa học có bài mới cho người dùng.

---

## 4. Kiến trúc Kỹ thuật & Các Cơ chế Quan trọng Đã Tối ưu

### 4.1. Xử lý PDF & Khử Watermark ([`scripts/pdf_processor.py`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/scripts/pdf_processor.py))
- Tự động gỡ mật khẩu `/Encrypt`, xóa lớp vector stream (`QuickPDFGS`), Form XObject, inline image và các annotation link quảng cáo (`tlot.cc`, `tailieuonthi.net`).
- Với các trang PDF bị phẳng hóa thành ảnh (`QuickPDFIm`), dùng thuật toán **Inverse Alpha Unblending** kết hợp bộ template đa kích thước [`assets/quickpdf_wm_templates.npz`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/assets/quickpdf_wm_templates.npz) để khôi phục nền gốc mà không làm mất chữ cùng màu (như chữ xanh của Hocmai), banner màu hay đường kẻ bảng (`RGB=229..240`).
- Đóng dấu [`assets/watermark.png`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/assets/watermark.png) (`school.unizvn.com`) ở góc dưới bên phải mỗi trang.

### 4.2. Tải File/Video Khóa Tải (`canDownload: false`) & Vượt Quota 24h ([`scripts/drive_fallback_downloader.py`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/scripts/drive_fallback_downloader.py))
Khi Google Drive API trả về `HTTP 403` (do file khóa nút tải xuống `canDownload: false` hoặc vượt giới hạn tải 24h `downloadQuotaExceeded`), script Python tự động chạy qua các tầng fallback:
- **Tầng 1a (Chủ lực cho Video khóa tải):** Lấy OAuth Bearer Token của `hung264656@gmail.com` (`get_hung_oauth_token()`), gọi trực tiếp `https://drive.google.com/get_video_info?docid=<ID>&drive_originator_app=303` kèm header `Authorization: Bearer <token>`, nhận cookie `DRIVE_STREAM` từ `Set-Cookie`, gửi request probe `Range: bytes=0-0` để lấy URL máy chủ CDN cuối (`resolved_url = resp.geturl()`), sau đó tải song song các đoạn `Range` 8 MB và remux qua `ffmpeg -c copy -movflags +faststart`.
- **Tầng 1b:** Thử `get_video_info` bằng cookie trình duyệt Chrome qua các phiên `&authuser=0`, `""`, `&authuser=1..3`.
- **Tầng 2:** Tải qua `https://drive.usercontent.google.com/download?id=<ID>&export=download&confirm=t` (tự động bóc tách các input ẩn `uuid`, `at` từ trang cảnh báo quét virus cho file > 100 MB).
- **Tầng 3:** Dùng kỹ thuật `files.copy` trên Drive API để tạo bản sao tạm thời vào Drive của `hung264656@gmail.com`, tải bản sao xuống rồi xóa bản sao tạm (vượt hoàn toàn lỗi `Quota Exceeded 24h`), hoặc fallback qua `yt-dlp`.

### 4.3. Resumable Upload Ổn định qua `/usr/bin/curl --http1.1` ([`server.js`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/server.js#L1023-L1049))
- **Lưu ý quan trọng:** Không dùng `fetch(uploadUrl, { method: 'PUT', body: Readable.toWeb(...) })` của Node 26 `undici` cho bước `PUT` dữ liệu lớn vì dễ bị treo stream vô thời hạn với các file > 90 MB.
- Hàm `uploadLocalFileToDrive` trong [`server.js`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/server.js#L1023-L1049) sử dụng `/usr/bin/curl` với cờ **`--http1.1`** (tránh lỗi kẹt cửa sổ luồng HTTP/2 `WINDOW_UPDATE` của LibreSSL trên macOS), `--speed-limit 10240 --speed-time 45` và `--max-time` tính động theo dung lượng file (`180s` đến `7200s`).

### 4.4. Lưu ý về Khóa Empire Team & Vật Lý IPclass
- **Empire Team (`HSA EMPIRE 2K9`, `V-ACT 2K9 EMPIRE TEAM`):** Trên Drive nguồn, Empire thường để PDF trong các thư mục `TÀI LIỆU` / `FILE ĐỀ` tách biệt hoặc lệch tên ngày so với video. Trên [`school.unizvn`](file:///Users/quochung/Project/School/school.unizvn), thuật toán ghép bài học đã được bổ sung bước khớp theo số buổi/chuyên đề để gắn đúng tài liệu PDF vào bài giảng video.
- **Vật Lý Thầy Thắng, Thầy Tiến IPclass 2K9:** Nhiều chương trên thư mục Drive nguồn chỉ có video mà không có PDF vì giáo viên để link PDF lẻ trong Google Sheet con ([`tmp/ipclass_ly_subsheet.xlsx`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/tmp/ipclass_ly_subsheet.xlsx)). Các PDF từ subsheet này đã được quét, đóng dấu `UNI` và bổ sung lên đúng các thư mục chương tương ứng trên `SCHOOL` Drive.

---

## 5. Trạng thái Hiện tại (Cập nhật ngày `23/11/2026`)

- **Đợt đồng bộ hoàn tất gần nhất:** Ngày **`21/11/2026`** (GitHub commit `fca0e8d` trên repo `Dowload-drive`).
- **Lịch sử các đợt đồng bộ gần đây:**
  - `12/11/2026` (`ceea534`): Hoàn tất `56/56` khóa (`+827 PDF`, `+586 Video`)
  - `14/11/2026` (`fc3e6b1`): Hoàn tất `56/56` khóa (`+1,521 PDF`, `+1,406 Video`)
  - `17–19/11/2026` (`d1d442b`): Hoàn tất `56/56` khóa (`+1,459 PDF`, `+1,354 Video`)
  - `21/11/2026` (`fca0e8d`): Hoàn tất `56/56` khóa (`+241 PDF`, `+359 Video`, `0 lỗi`)
- **Tổng quy mô kho `SCHOOL` Drive (`1KBiUmgMtLOxlK7oJRStIP63sL_WAC1AP`) hiện tại:**
  - **PDF (`UNI`):** `33,911` đường dẫn bài học (`18,943` file nguồn duy nhất) trong [`data/_pdf_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_pdf_sync_db.json)
  - **Video:** `27,823` đường dẫn bài học (`21,605` file nguồn duy nhất) trong [`data/_video_sync_db.json`](file:///Users/quochung/.gemini/antigravity/scratch/uni-sheet-drive-tool/data/_video_sync_db.json)
- **Việc tiếp theo:** Khi người dùng yêu cầu cập nhật định kỳ, thực hiện theo đúng **Mục 3 (Quy trình Chuẩn SOP)** ở trên.
