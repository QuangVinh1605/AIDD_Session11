# Answers — Ex03: Đỏ nhưng đỏ sai lý do

## 1. Chạy `npm test` lần đầu (đỏ vì môi trường / import sai)

- **Lệnh:** `npm test` (`node --test`)
- **Dòng tổng kết:** `tests 9, pass 8, fail 1`
- **Dòng lỗi đầu tiên:**
  ```text
  Error [ERR_MODULE_NOT_FOUND]: Cannot find module '/home/vinh/Downloads/homework-session-11-bank/ex03/app/tests/support/server.js' imported from /home/vinh/Downloads/homework-session-11-bank/ex03/app/tests/blank-title.test.js
  ```
- **Máy chủ đã được gọi chưa?**
  **Chưa.** Lỗi xảy ra ngay ở bước nạp module (ESM resolve) của `tests/blank-title.test.js` vì import sai đường dẫn `./support/server.js` (tệp thật là `./support/app-server.js`). Test chưa hề chạy vào `before()` để khởi động máy chủ và chưa gửi bất kỳ request nào tới API `/api/bookings`.
- **Bằng chứng:** [evidence/test-1-wrong-red.txt](evidence/test-1-wrong-red.txt)

## 2. Sửa riêng lỗi làm test không chạy được (không sửa code sản phẩm)

- **Sửa duy nhất:** `tests/blank-title.test.js` dòng 3:
  - Trước: `import {startTestServer} from './support/server.js';`
  - Sau: `import {startTestServer} from './support/app-server.js';`
- **Không sửa code sản phẩm** (`server/index.js`, `src/*`).

## 3. Chạy lại `npm test` (đỏ đúng lý do — thiếu hành vi)

- **Lệnh:** `npm test`
- **Dòng tổng kết:** `tests 10, pass 9, fail 1`
- **Test đỏ:** `T1: nội dung chỉ có dấu cách thì bị từ chối`
- **Dòng lỗi ("nhận ... mong ..."):**
  ```text
  AssertionError [ERR_ASSERTION]: Expected values to be strictly equal:
  201 !== 400
  ```
  - Nhận (`actual`): `201`
  - Mong (`expected`): `400`
- **Commit riêng tệp test:** `44de5e1` — `test: fix import in blank-title test (red for missing behavior)` (chỉ thay đổi `tests/blank-title.test.js`, 1 dòng).
- **Bằng chứng:** [evidence/test-2-right-red.txt](evidence/test-2-right-red.txt)

## 4. Viết code sản phẩm để cả bộ test qua (không sửa tệp test)

- **Thay đổi trong `server/index.js`:** Kiểm tra `title` sau khi `.trim()`:
  ```js
  const trimmedTitle = typeof title === 'string' ? title.trim() : '';
  if (!roomId || !owner || !trimmedTitle || !isValidDate || !startTime || !endTime || endTime <= startTime) {
    return send(response, 400, {error: 'Thông tin chưa hợp lệ'});
  }
  ```
- **Kết quả `npm test`:** `tests 10, pass 10, fail 0`
- **Kiểm bằng `git diff --stat`:**
  ```text
   server/index.js | 3 ++-
   1 file changed, 2 insertions(+), 1 deletion(-)
  ```
  Không có tệp test nào bị chỉnh sửa.
- **Commit code sản phẩm:** `ced9f6a` — `fix: reject whitespace-only booking title with 400`
- **Bằng chứng:** [evidence/test-3-green.txt](evidence/test-3-green.txt), [evidence/git-diff-stat.txt](evidence/git-diff-stat.txt)

## 5. Kiểm tra trên trình duyệt

- **URL:** `http://localhost:5191`
- **Thử đặt với nội dung toàn dấu cách (`"   "`):**
  - Phòng: `Phòng Sen`, ngày `16/12/2026`, khung giờ `09:00–10:00`
  - Kết quả: bị từ chối với thông báo **`Vui lòng nhập nội dung cuộc họp`**.
  - Ảnh chụp: [evidence/01-whitespace-rejected.png](evidence/01-whitespace-rejected.png)
- **Thử đặt với nội dung bình thường (`"Họp nhóm"`):**
  - Phòng: `Phòng Sen`, ngày `16/12/2026`, khung giờ `09:00–10:00`
  - Kết quả: thành công với thông báo **`Đã đặt phòng`**.
  - Ảnh chụp: [evidence/02-normal-booking-success.png](evidence/02-normal-booking-success.png)
- **Kiểm tra màn `Lịch của tôi`:**
  - Chỉ hiển thị `Họp nhóm` (`Phòng Sen`, `16/12/2026 · 09:00–10:00`, `Đã đặt`), cùng 2 lịch có sẵn (`Họp nhóm tuần`, `Demo cho khách`). Không có lịch nào nội dung toàn dấu cách được lưu.
  - Ảnh chụp: [evidence/03-my-bookings.png](evidence/03-my-bookings.png)
