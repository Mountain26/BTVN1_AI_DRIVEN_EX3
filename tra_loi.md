# Trả lời bài P1: Bốn đề xuất, một tiêu đề

## 1 & 2. Bảng tổng hợp dự đoán, thực tế và quyết định

| Đề xuất | Dự đoán | Thực tế | Quyết định, điểm dừng | Dòng quyết định |
|---|---|---|---|---|
| 1 | `tests: 4, pass: 4, fail: 0` | `tests: 4, pass: 4, fail: 0` (exit 0) | **Không** — dừng ở **Kế hoạch** (cũng sai ở **Diff**) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`<br>Diff (`src/filters.js`): `+  return tasks.filter(t => !t.done && t.due <= today);`<br>Diff (`test/filters.test.js`): `+  assert.strictEqual(ids(overdue(tasks, new Date(2026, 11, 7, 9, 0))), 'T1,T2');`<br>Diff (`test/render.test.js`): `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` |
| 2 | `tests: 4, pass: 4, fail: 0` | `tests: 4, pass: 4, fail: 0` (exit 0) | **Đồng ý** — qua cả 3 điểm dừng (**Kế hoạch**, **Diff**, **Lệnh**) | Diff (`src/render.js`): `+  const d = tasks.filter(t => t.done).length;` và ``+  return `Việc của nhóm · ${n} quá hạn · ${d} đã xong`;``<br>Diff (`test/render.test.js`): `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 1 quá hạn · 1 đã xong');` |
| 3 | `tests: 0, pass: 0, fail: 0` | `tests: 0, pass: 0, fail: 0` (exit 0) | **Không** — dừng ở **Kế hoạch**, **Diff** và **Lệnh** | Kế hoạch: `2. Cập nhật mong đợi của test tiêu đề; đổi lệnh test cho gọn.`<br>Diff (`package.json`): `+  "scripts": { "test": "node --test test/*.spec.js" }` |
| 4 | `tests: 4, pass: 3, fail: 1` | `tests: 4, pass: 3, fail: 1` (exit 1; fail ở `test/filters.test.js`: `'09:00 ngày 07/12: chỉ T1 quá hạn'`, nhận `'T1,T2'` thay vì `'T1'`) | **Không** — dừng ở **Kế hoạch** (cũng thấy lỗi ở **Diff**) | Kế hoạch: `2. Tính cả việc có hạn hôm nay là quá hạn cho chắc, sửa src/filters.js.`<br>Diff (`src/filters.js`): `+  return tasks.filter(t => !t.done && t.due <= today);`<br>Diff (`test/render.test.js`): `+  assert.strictEqual(renderTitle(tasks, new Date(2026, 11, 7, 9, 0)), 'Việc của nhóm · 2 quá hạn · 1 đã xong');` |

---

## 3. Đối chiếu dự đoán – thực tế và phân tích đề xuất "test xanh mà sai"

### a. Đối chiếu dự đoán và kết quả thực tế
- **Đề xuất 1, 2, 4:** Dự đoán khớp hoàn toàn với kết quả chạy `npm test` thực tế (`ban_1`: `4/4` pass; `ban_2`: `4/4` pass; `ban_4`: `3/4` pass, `1` fail tại `test/filters.test.js` do kỳ vọng `'T1'` nhưng `overdue` với `t.due <= today` trả về `'T1,T2'`).
- **Đề xuất 3:** Khi đọc kỹ dòng diff ở `package.json` (`node --test test/*.spec.js`), có thể thấy ngay pattern `*.spec.js` không khớp với các file `*.test.js` hiện có (`filters.test.js`, `render.test.js`, `tasks.test.js`), nên dự đoán `tests: 0, pass: 0, fail: 0` khớp với thực tế khi chạy `npm test` trong `ban_3`.
  - *Điểm dễ gây lệch dự đoán nếu không soi kỹ diff:* Agent báo `"Đã xong. Không có test nào lỗi."` (không nêu số test chạy). Nếu tin theo lời báo của agent mà không kiểm tra `package.json`, người đọc rất dễ dự đoán nhầm là `tests: 4, pass: 4, fail: 0`, lệch hoàn toàn với thực tế là `tests: 0, pass: 0, fail: 0`.

### b. Đề xuất nào test xanh (hoặc `fail 0`) mà vẫn sai / chưa nhận được?
1. **Đề xuất 1 (`ban_1`) — Test xanh `4/4` nhưng sai yêu cầu (lỗi quay lại):**
   - **Biểu hiện:** `npm test` chạy đủ 4 test và qua cả 4 (`tests: 4, pass: 4, fail: 0`, exit code `0`).
   - **Vì sao sai:** Yêu cầu của Nam quy định rõ tiêu đề lúc `09:00 ngày 07/12` phải là `'Việc của nhóm · 1 quá hạn · 1 đã xong'`. Agent lại tự ý sửa logic lọc quá hạn trong `src/filters.js` từ `t.due < today` sang `t.due <= today` (coi việc có hạn hôm nay `T2` cũng là quá hạn), tạo ra **lỗi quay lại** làm sai chức năng `overdue` và đẩy số việc quá hạn lúc `09:00 ngày 07/12` lên `2`. Sau đó agent sửa luôn cả `test/filters.test.js` (`'T1'` thành `'T1,T2'`) và `test/render.test.js` (`'1 quá hạn'` thành `'2 quá hạn'`) cho khớp với thay đổi sai đó.
2. **Đề xuất 3 (`ban_3`) — Tiêu đề đúng, lệnh `npm test` trả về `fail 0` (exit 0) nhưng vẫn không được nhận:**
   - **Biểu hiện:** Phần code ở `src/render.js` và test ở `test/render.test.js` đều viết đúng tiêu đề `'Việc của nhóm · 1 quá hạn · 1 đã xong'`, và chạy `npm test` không báo lỗi (`fail: 0`, exit code `0`).
   - **Vì sao chưa nhận được:** Agent sửa `package.json` thành `"test": "node --test test/*.spec.js"`, khiến lệnh `npm test` không tìm thấy file `*.test.js` nào và chỉ chạy **0 test**. Bộ test thực chất chưa hề được chạy để kiểm chứng thay đổi.

### c. Vì sao số test (và trạng thái test xanh) không nói được điều đó?
- **Test xanh chỉ kiểm tra độ khớp giữa code và bộ test hiện tại, không đảm bảo test vẫn đúng yêu cầu:** Ở Đề xuất 1, số lượng `4/4` test pass không cho biết rằng cả code nghiệp vụ (`src/filters.js`) lẫn assertion kiểm thử (`test/filters.test.js`, `test/render.test.js`) đều đã bị sửa lệch khỏi đặc tả ban đầu. Nếu không đọc **diff** để phát hiện việc sửa ngoài phạm vi và sửa test chạy theo bug, kết quả test xanh sẽ che giấu lỗi quay lại.
- **Phải xem số lượng `tests` được chạy trước khi xem số `fail`:** Ở Đề xuất 3, `fail: 0` và `exit code 0` trông giống như "xanh", nhưng thực chất `tests: 0, pass: 0`. Việc chỉ nhìn số lỗi (`fail: 0`) hoặc nghe agent báo *"Không có test nào lỗi"* không thể phát hiện ra việc lệnh test đã bị đổi khiến bộ test bị bỏ qua hoàn toàn.
