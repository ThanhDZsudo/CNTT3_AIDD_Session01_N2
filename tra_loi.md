# Trả lời bài N2: "Không có test nào lỗi"

## 1. Kết quả `npm test` trước và sau mỗi lần sửa

### Trước khi sửa (nguyên bản)
- Cấu hình trong `package.json`: `"test": "node --test test/*.spec.js"`.
- Kết quả chạy `npm test` trong `starter/todo-app`:
  - Mã thoát: `0`
  - Tóm tắt: `# tests 0`, `# suites 0`, `# pass 0`, `# fail 0`
- Nhận xét: Lệnh không khớp tệp test nào vì cả ba tệp trong `test/` đều có đuôi `.test.js` (`filters.test.js`, `render.test.js`, `tasks.test.js`), nên không có test nào được chạy.

### Sau lần sửa 1: sửa `package.json`
- Thay đổi: đổi `"test": "node --test test/*.spec.js"` thành `"test": "node --test test/*.test.js"`.
- Kết quả chạy `npm test` trong `starter/todo-app`:
  - Mã thoát: `1`
  - Tóm tắt: `# tests 4`, `# suites 0`, `# pass 3`, `# fail 1`
  - Chi tiết test lỗi: `not ok 3 - tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12` gặp `TypeError: Cannot read properties of undefined (reading 'getFullYear')` tại `todayLocal` (`src/filters.js:2:17`), được gọi từ `overdue` (`src/filters.js:8:17`) và `renderTitle` (`src/render.js:3:13`).
- Nguyên nhân: Trong `src/render.js`, hàm `renderTitle(tasks, now)` gọi `overdue(tasks)` mà thiếu tham số `now`, khiến `now` là `undefined`.

### Sau lần sửa 2: sửa `src/render.js`
- Thay đổi: sửa dòng `const n = overdue(tasks).length;` thành `const n = overdue(tasks, now).length;`.
- Kết quả chạy `npm test` trong `starter/todo-app`:
  - Mã thoát: `0`
  - Tóm tắt: `# tests 4`, `# suites 0`, `# pass 4`, `# fail 0`
  - Cả 4 test đều qua (`ok 1` đến `ok 4`).

### Kết quả tự kiểm (`node kiem_tra.js` trong thư mục `N2`)
- Kết quả: `7/7 mục đạt`.

## 2. Vì sao câu "không có test nào lỗi" của agent đúng mà vẫn không đủ để nhận?

- **Đúng về mặt kỹ thuật / câu chữ:** Khi chạy `npm test` ban đầu, lệnh thoát với mã `0` và in `# fail 0`, tức đúng là không có test nào báo lỗi.
- **Nhưng không đủ để nghiệm thu:** Vì `# tests 0` — thực chất **không có test nào được chạy**. Lệnh `node --test test/*.spec.js` không tìm thấy tệp nào nên kết thúc ngay với `0` test chạy và `0` test lỗi.
- **Rủi ro thực tế:** Một bài kiểm tra chỉ có giá trị khi thực sự chạy được đúng các test cần kiểm chứng. Ở đây dự án có 3 tệp test với 4 test, và hàm `renderTitle` trong `src/render.js` vẫn đang lỗi (`TypeError` do thiếu `now`). Nếu chỉ nghe agent báo "không có test nào lỗi" mà không nhìn `# tests 0`, Nam sẽ gửi nhầm sản phẩm lỗi cho chị Linh.
- **Bài học cho chặng kiểm tra:** Khi đọc kết quả kiểm thử (của bản thân hoặc của agent), phải kiểm tra **số test đã chạy (`# tests`) trước rồi mới xem số test lỗi (`# fail`)**, đồng thời đối chiếu số test chạy được với số test thực tế của dự án (4 test) để tránh tin vào kết quả "xanh giả" (`# tests 0, # fail 0`).
