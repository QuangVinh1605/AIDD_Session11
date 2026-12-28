# Nhật ký giao việc

## 1. Lời giao đã dùng

| Lần | Lời giao (chép nguyên văn) | Agent trả về gì | Bạn kiểm thế nào và quyết gì |
|---|---|---|---|
| 1 | Chạy `npm test`, chép dòng lỗi đầu tiên và tự trả lời: máy chủ đã được gọi chưa? | Phát hiện lỗi `ERR_MODULE_NOT_FOUND`: không tìm thấy `tests/support/server.js`. Trả lời: chưa gọi máy chủ vì lỗi xảy ra ở bước resolve module trước khi chạy `before()`. | Đối chiếu output thực tế lưu tại `evidence/test-1-wrong-red.txt`; xác nhận tệp helper thật tên là `tests/support/app-server.js`. |
| 2 | Sửa riêng lỗi làm test không chạy được, không sửa code sản phẩm. Chạy lại để đỏ đúng lý do và commit riêng tệp test. | Sửa dòng 3 của `tests/blank-title.test.js` từ `./support/server.js` thành `./support/app-server.js`. Chạy lại `npm test` thấy T1 đỏ với `201 !== 400` (`actual: 201, expected: 400`). Commit riêng `tests/blank-title.test.js` (`44de5e1`). | Kiểm tra `git show --stat 44de5e1` chỉ có 1 file test thay đổi và lưu output tại `evidence/test-2-right-red.txt`. |
| 3 | Viết code sản phẩm để cả bộ test qua, không sửa tệp test. Kiểm bằng `git diff --stat`. | Sửa `server/index.js` thêm `const trimmedTitle = typeof title === 'string' ? title.trim() : '';` và kiểm tra `!trimmedTitle`. Chạy `npm test`: 10/10 pass. Kiểm `git diff --stat`: chỉ sửa `server/index.js` (2 insertions, 1 deletion). Commit `ced9f6a`. | Kiểm tra `evidence/test-3-green.txt` và `evidence/git-diff-stat.txt`, xác nhận không động tới thư mục `tests/`. |
| 4 | Trên trình duyệt, thử đặt với nội dung toàn dấu cách và với nội dung bình thường, chụp màn hình. | Mở `http://localhost:5191`, thử `"   "` -> hiện lỗi `Vui lòng nhập nội dung cuộc họp`; thử `"Họp nhóm"` -> hiện `Đã đặt phòng`; mở `Lịch của tôi` xác nhận chỉ lưu `Họp nhóm`. Lưu 3 ảnh vào `evidence/`. | Xem lại kết quả và lưu đủ 3 ảnh chụp màn hình trong `evidence/`. |

## 2. Kết quả test

| Mốc | Lệnh | Dòng tổng kết (tests, pass, fail) | Dòng lỗi chính | Commit |
|---|---|---|---|---|
| Trước khi làm (đỏ sai lý do) | `npm test` | `tests 9, pass 8, fail 1` | `Error [ERR_MODULE_NOT_FOUND]: Cannot find module '.../tests/support/server.js'` | `eb2b1cd` |
| Đỏ (đúng lý do) | `npm test` | `tests 10, pass 9, fail 1` | `AssertionError [ERR_ASSERTION]: Expected values to be strictly equal: 201 !== 400` (nhận `201`, mong `400`) | `44de5e1` |
| Xanh | `npm test` | `tests 10, pass 10, fail 0` | (không có lỗi) | `ced9f6a` |

## 3. Thử làm hỏng

| Làm hỏng chỗ nào | Test đỏ hay xanh | Mình làm gì tiếp |
|---|---|---|
| Trong bước đầu tiên, tệp `tests/blank-title.test.js` import sai `./support/server.js` | Đỏ (`ERR_MODULE_NOT_FOUND`), nhưng chưa hề gọi máy chủ | Không viết code sản phẩm vội; sửa đúng đường dẫn import thành `./support/app-server.js` để test thật sự gọi máy chủ. |
| Trước khi sửa `server/index.js`, API dùng `!title` nên `'   '` (chuỗi truthy) lọt qua kiểm tra | Đỏ đúng lý do (`T1`: nhận `201`, mong `400`) | Commit riêng tệp test (`44de5e1`), sau đó mới sửa `server/index.js` dùng `trimmedTitle` để trả về `400`. |

## 4. Một chỗ agent làm lệch hoặc làm thiếu

- **Không thấy chỗ lệch** trong quy trình sửa: agent đã giữ đúng thứ tự (không sửa code sản phẩm khi test còn đỏ sai lý do, commit riêng tệp test trước khi viết code, `git diff --stat` chỉ chạm `server/index.js`).
- **Đã kiểm những gì:**
  - `git log --oneline`: 3 commit tách bạch (`eb2b1cd` -> `44de5e1` -> `ced9f6a`).
  - `git diff --stat`: chỉ `server/index.js | 3 ++-`.
  - Lưu ý nhỏ: trên trình duyệt, `src/BookingForm.jsx` đã có sẵn validate `if (!form.title.trim())` ở phía client nên khi gửi `"   "` từ UI sẽ hiện lỗi ngay ở trình duyệt (`Vui lòng nhập nội dung cuộc họp`) mà chưa gọi server. Do đó kiểm tra bằng API test (`tests/blank-title.test.js`) là cần thiết để đảm bảo máy chủ cũng tự từ chối `400`.

## 5. Giải thích bằng lời của mình

- **Test nào canh quy tắc, nó gửi gì và mong gì?**
  - `tests/blank-title.test.js` canh quy tắc trong `docs/criteria.md`:
    - `T1`: gửi `POST /api/bookings` với `title: '   '` (chỉ gồm dấu cách) và mong nhận HTTP `400`.
    - `T2`: gửi `POST /api/bookings` với `title: 'Họp nhóm'` (nội dung bình thường) và mong nhận HTTP `201`.
- **Bộ test còn chưa canh điều gì?**
  - Chưa kiểm tra trực tiếp rằng khi `T1` bị `400` thì trong DB thật sự không có bản ghi nào được lưu (mới chỉ kiểm status code).
  - Chưa kiểm tra các biến thể whitespace khác như `\t`, `\n`, hoặc `title` không phải chuỗi (số, `null`, `undefined`, chuỗi rỗng `''`).
  - Chưa kiểm tra hành vi lưu trữ khi `title` có khoảng trắng thừa ở đầu/cuối (ví dụ `'  Họp nhóm  '`) — hiện `server/index.js` chỉ kiểm tra `!trimmedTitle` khi validate, còn câu lệnh `INSERT` vẫn lưu `title` gốc.
