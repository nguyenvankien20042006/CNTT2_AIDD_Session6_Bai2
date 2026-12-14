## Lệnh

- Chạy API cục bộ tại cổng 3000: `npm start`
- Chạy bộ test tự động: `npm test`
- Chạy kiểm đầy đủ (test và kiểm tên theo quy ước): `npm run check`
- Chạy riêng script kiểm quy ước đặt tên: `node scripts/check_names.js`
- Xem thay đổi chưa commit trong repo: `git status`

## Cấu trúc thư mục

- `src/server.js`: khởi tạo HTTP server (`createServer`) và khai báo bảng `routes`
- `src/routes/devices.js`: các hàm xử lý route `/devices` (`onListDevices`, `onGetDevice`, `onBorrowDevice`, `onReturnDevice`)
- `src/store/device_store.js`: đọc và ghi dữ liệu JSON (`readDevices`, `writeDevices`)
- `src/lib/text.js`: hàm dùng chung cho mã và tên (`normalizeCode`, `compareCode`, `sameName`)
- `src/lib/reply.js`: hàm phản hồi JSON và đọc body (`reply`, `replyError`, `readBody`)
- `data/devices.json`: dữ liệu thiết bị thật của nhóm
- `scripts/check_names.js`: script kiểm quy ước đặt tên tệp, route và hàm xử lý
- `test/start_server.js`: mở API test với dữ liệu tạm (`startServer`)
- `test/devices.test.js`, `test/text.test.js`: các tệp test của API và hàm chữ

## Quy ước code

- Tên tệp trong `src/` và `test/` dùng chữ thường nối bằng dấu gạch dưới `_`, ví dụ `device_store.js`, `devices.test.js`
- Đường dẫn route dùng chữ thường nối bằng dấu gạch ngang `-` và bắt đầu bằng `/`, ví dụ `/devices/:code/borrow`
- Hàm xử lý route đặt tên bắt đầu bằng `on` (như `onListDevices`), viết trong `src/routes/devices.js` và khai báo trong bảng `routes` của `src/server.js`
- Chuẩn hóa mã và sắp xếp mã dùng hàm có sẵn `normalizeCode`, `compareCode` (và `sameName` cho tên người) ở `src/lib/text.js`, không viết lại hàm mới
- Phản hồi JSON gọi `reply` (`{ "ok": true, "data": ... }`) hoặc `replyError` (`{ "ok": false, "code", "message" }`) ở `src/lib/reply.js`

## Không được làm

- Không sửa tay `data/devices.json` và không để code hoặc test ghi vào tệp này (đây là sổ mượn thật của nhóm; test phải dùng bản sao tạm qua `DEVICE_DATA`)
- Không sửa `scripts/check_names.js` để bỏ qua lỗi (đây là luật đặt tên chung của nhóm; sai tên phải sửa mã nguồn)
- Không cài thêm gói npm ngoài hay chạy `npm install` (dự án dùng Node thuần, không phụ thuộc gói bên ngoài)
- Không tự ý chạy `git commit` (Nam phải đọc diff và tự quyết định việc commit)
- Không viết hàm mới trùng chức năng với `normalizeCode`, `compareCode`, `sameName` (tránh lặp logic và lệch hành vi xử lý mã)
