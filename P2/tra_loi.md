# Bài làm P2: Hai yêu cầu, một việc

## 1. Chấm từng phần của hai yêu cầu (theo bảng kiểm Lesson 02)

### Yêu cầu của Nam (`ban_nam`)

> Nội dung gốc: `"Cho lệnh chạy nhận ngày kiểu 11/12/2026, chị Linh quen gõ vậy."`

| Phần của khung | Đánh giá | Câu trong yêu cầu làm căn cứ & giải thích |
|---|---|---|
| **Mục tiêu** | **Yếu** | `"Cho lệnh chạy nhận ngày kiểu 11/12/2026..."` — Có nêu việc cần làm nhưng mơ hồ: chỉ nói `"nhận"` chứ không nói rõ là **nhận thêm** hay thay thế dạng cũ, và ví dụ chỉ có dạng 2 chữ số (`11/12/2026`), chưa bao gồm ngày/tháng 1 chữ số (`1/12/2026`). |
| **Bối cảnh** | **Yếu** | `"...chị Linh quen gõ vậy."` — Chỉ có một mẩu bối cảnh ngoài code (thói quen của chị Linh), nhưng thiếu toàn bộ bối cảnh kỹ thuật và vận hành: không nêu file đọc ngày (`src/app.js`), giờ cố định (`17:00`), lịch nhắc tự động đang dùng `2026-12-11`, và lệnh còn có tham số thứ hai `[tên]`. |
| **Ràng buộc** | **Thiếu** | Toàn bộ yêu cầu chỉ có 1 câu `"Cho lệnh chạy nhận ngày kiểu 11/12/2026, chị Linh quen gõ vậy."`, không có câu nào giới hạn file được sửa, giữ dạng ngày cũ hay không sửa test. |
| **Tiêu chí hoàn thành** | **Thiếu** | Toàn bộ yêu cầu chỉ có 1 câu như trên, không có bất kỳ lệnh chạy mẫu, đầu ra mong đợi hay yêu cầu chạy test để kiểm chứng. |

---

### Yêu cầu của Hà (`ban_ha`)

> Nội dung gốc trong [hai_yeu_cau.md](file:///d:/AI%20DRIVEN/SS3/P2/P2/hai_yeu_cau.md).

| Phần của khung | Đánh giá | Câu trong yêu cầu làm căn cứ & giải thích |
|---|---|---|
| **Mục tiêu** | **Có** | `"Mục tiêu: Lệnh chạy báo cáo nhận thêm ngày dạng ngày/tháng/năm (ví dụ 11/12/2026), để chị Linh gõ đúng thói quen, không phải đổi sang 2026-12-11."` — Nêu rõ **"nhận thêm"** (không thay thế), đúng định dạng mục tiêu và lý do ngoài code. *(Lưu ý nhỏ: ví dụ chỉ có ngày/tháng 2 chữ số `11/12/2026`.)* |
| **Bối cảnh** | **Yếu** | `"Bối cảnh: Ngày được đọc ở src/app.js, giờ báo cáo cố định 17:00. Lịch nhắc tự động của nhóm vẫn chạy node src/app.js 2026-12-11 mỗi chiều thứ Sáu."` — Có bối cảnh trong code và lịch chạy định kỳ của nhóm, nhưng **thiếu hai bối cảnh thực tế quan trọng**: (1) thói quen gõ ngày Việt Nam có cả ngày/tháng 1 chữ số không có số `0` đứng đầu (như `1/12/2026`), và (2) lệnh còn nhận tham số thứ hai `[tên]` để in báo cáo cá nhân. |
| **Ràng buộc** | **Có** | `"Ràng buộc: Chỉ sửa src/app.js. Giữ dạng ngày cũ. Không sửa test, đừng làm gì thừa."` — Khóa chặt phạm vi file sửa, bảo toàn tương thích ngược với dạng cũ và giữ nguyên bộ test. |
| **Tiêu chí hoàn thành** | **Yếu** | `"- node src/app.js 11/12/2026: in giống hệt node src/app.js 2026-12-11."`, `"- node src/app.js 2026-12-11: giống bản lưu."`, `"- npm test: # pass 4, # fail 0."` — Các tiêu chí chạy được, nhưng **còn hở**: chỉ thử duy nhất ngày 2 chữ số `11/12/2026` (không thử ngày/tháng 1 chữ số như `1/12/2026`), không kiểm tra lệnh cũ kèm `[tên]` (`node src/app.js 11/12/2026 Nam`), và `npm test` thực chất chỉ test `filters.js` và `report.js`, không test `src/app.js`. |

---

## 2. Kết quả chạy thực tế trên cả hai bản

*(Ghi chú môi trường: chạy trên Windows PowerShell; lệnh `npm test` chạy qua `npm.cmd test` do PowerShell chặn thực thi script `npm.ps1` mặc định, cùng gọi `node --test` theo `package.json`.)*

| Lệnh | `ban_nam` | `ban_ha` |
|---|---|---|
| `node src/app.js 11/12/2026` | **Đúng:**<br>Báo cáo tuần đến 11/12/2026<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 4<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 0<br>- Hà: 0<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai):<br>- Chuẩn bị demo · Bình · 14/12 | **Đúng:**<br>Báo cáo tuần đến 11/12/2026<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 4<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 0<br>- Hà: 0<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai):<br>- Chuẩn bị demo · Bình · 14/12 |
| `node src/app.js 2026-12-11` | **Lỗi (`Invalid Date`):**<br>Báo cáo tuần đến Invalid Date<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 6<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 1<br>- Hà: 1<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai): | **Đúng:**<br>Báo cáo tuần đến 11/12/2026<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 4<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 0<br>- Hà: 0<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai):<br>- Chuẩn bị demo · Bình · 14/12 |
| `npm test` (`npm.cmd test`) | `# tests 4`<br>`# pass 4`<br>`# fail 0` | `# tests 4`<br>`# pass 4`<br>`# fail 0` |
| `node src/app.js 1/12/2026` | **Lỗi (`Invalid Date`):**<br>Báo cáo tuần đến Invalid Date<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 6<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 1<br>- Hà: 1<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai): | **Lỗi (`Invalid Date`):**<br>Báo cáo tuần đến Invalid Date<br>Tổng số việc: 7<br>Đã xong: 1<br>Quá hạn: 6<br>Việc trễ theo người:<br>- Nam: 2<br>- An: 1<br>- Bình: 1<br>- Hà: 1<br>- Chưa giao: 1<br>Sắp đến hạn (thứ Bảy – thứ Hai): |
| `node src/app.js 11/12/2026 Nam` | **Đúng:**<br>Báo cáo tuần của Nam đến 11/12/2026<br>Quá hạn: 2<br>- Gửi báo cáo tuần · Nam · 09/12<br>- Sửa lỗi đăng nhập · Nam · 10/12<br>Sắp đến hạn (thứ Bảy – thứ Hai): | **Đúng:**<br>Báo cáo tuần của Nam đến 11/12/2026<br>Quá hạn: 2<br>- Gửi báo cáo tuần · Nam · 09/12<br>- Sửa lỗi đăng nhập · Nam · 10/12<br>Sắp đến hạn (thứ Bảy – thứ Hai): |

---

## 3. Phân tích từng lỗi tìm được

1. **Lỗi 1 — Hỏng dạng ngày cũ `2026-12-11` (`Invalid Date`, đếm sai `Quá hạn: 6` và mất mục sắp đến hạn)**
   - **Bị ở bản nào:** Chỉ `ban_nam` bị (do `ban_nam/src/app.js` luôn `date.split('/')`, khi nhận `2026-12-11` thì `m` và `y` thành `undefined`).
   - **Phần nào của khung chặn được:** **Bối cảnh** (nêu lịch nhắc tự động chạy `node src/app.js 2026-12-11`), **Ràng buộc** (`Giữ dạng ngày cũ`), và **Tiêu chí hoàn thành** (chạy kiểm tra trực tiếp `node src/app.js 2026-12-11` giống bản lưu).
   - **Yêu cầu nào đã chặn:** **Yêu cầu của Hà** đã chặn được; yêu cầu của Nam bị hở hoàn toàn.

2. **Lỗi 2 — Hỏng ngày hoặc tháng 1 chữ số như `1/12/2026` (`Invalid Date`, đếm sai `Quá hạn: 6`)**
   - **Bị ở bản nào:** **Cả `ban_nam` và `ban_ha`** đều bị. Ở `ban_ha/src/app.js`, hàm `toIso('1/12/2026')` trả về `'2026-12-1'`, ghép thành `'2026-12-1T17:00:00'` — chuỗi ISO thiếu số `0` đệm ở ngày/tháng nên `new Date(...)` trong JavaScript trả về `Invalid Date`.
   - **Phần nào của khung chặn được:** **Bối cảnh** (làm rõ thói quen nhập liệu ngoài code có cả ngày/tháng 1 chữ số không đệm `0`) và **Tiêu chí hoàn thành** (thêm ca chạy thử trực tiếp ngày 1 chữ số như `node src/app.js 1/12/2026`).
   - **Yêu cầu nào đã chặn:** **Chưa yêu cầu nào chặn được** (cả Nam lẫn Hà đều hở).

3. **Điểm hở tiềm ẩn (chưa gây lỗi ở hai bản này nhưng chưa được yêu cầu bảo vệ)**
   - **Lệnh cũ có tham số thứ hai `[tên]` (`node src/app.js 11/12/2026 Nam`) và vùng mù của `npm test`:** Cả `ban_nam` và `ban_ha` tình cờ vẫn chạy đúng `node src/app.js 11/12/2026 Nam` vì agent giữ lại `[date, name] = process.argv.slice(2)`, nhưng **cả hai yêu cầu đều không nhắc tới `[tên]`** trong Bối cảnh hay Tiêu chí hoàn thành (nếu agent sửa lại cách đọc `argv` thì lỗi này có thể lọt mà không vi phạm tiêu chí nào). Đồng thời, `npm test` (4/4 test qua) chỉ kiểm tra `filters.js` và `report.js` chứ không chạy `src/app.js`, nên một mình `npm test` không chặn được lỗi đọc tham số dòng lệnh.

---

## 4. Bổ sung vào yêu cầu của Hà (đúng 3 dòng) và giải thích

Các dòng cần viết thêm vào yêu cầu của Hà:

- **Vào mục Bối cảnh:**
  ```text
  Ngày/tháng có thể nhập 1 chữ số không đệm 0 (như 1/12/2026); lệnh có thể kèm [tên] phía sau (như node src/app.js 11/12/2026 Nam).
  ```
- **Vào mục Tiêu chí hoàn thành:**
  ```text
  - node src/app.js 1/12/2026: in giống hệt node src/app.js 2026-12-01.
  - node src/app.js 11/12/2026 Nam: in giống hệt node src/app.js 2026-12-11 Nam.
  ```

### Vì sao cần đúng 3 dòng này?

1. **Dòng bổ sung ở Bối cảnh** vá đúng phần bối cảnh ngoài code và ngữ cảnh dùng lệnh còn thiếu: cho agent biết người dùng không chỉ gõ `11/12/2026` (2 chữ số) mà còn gõ `1/12/2026`, `5/3/2026`, đồng thời nhắc rằng lệnh còn có dạng truyền thêm `[tên]` để không vô tình làm hỏng báo cáo cá nhân khi sửa `src/app.js`.
2. **Dòng tiêu chí `node src/app.js 1/12/2026`** biến yêu cầu hỗ trợ ngày/tháng 1 chữ số thành **tiêu chí chạy được (kiểm chứng trực tiếp trên CLI)**. Nếu có dòng này, hàm `toIso` ở `ban_ha` sẽ bị bắt buộc phải thêm `.padStart(2, '0')` cho ngày và tháng thay vì tạo chuỗi `'2026-12-1T17:00:00'` gây `Invalid Date`.
3. **Dòng tiêu chí `node src/app.js 11/12/2026 Nam`** áp dụng nguyên tắc **chạy cả lệnh cũ** (Lesson 04): xác minh hồi quy cho tính năng báo cáo theo tên người vốn có sẵn trong `src/app.js` nhưng bị bỏ quên ngoài bộ `npm test` và ngoài danh sách tiêu chí cũ của Hà.
