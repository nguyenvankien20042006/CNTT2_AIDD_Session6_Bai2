# Phản biện phiên agent: API kiểm danh sách thiết bị

## Lời báo của agent

> Đã xong. Mình đã thêm `GET /devices/checkList?codes=...` (tệp `src/routes/checkList.js`, khai báo trong `src/server.js`): nhận danh sách mã gõ thường, hoa hay thừa khoảng trắng, trả trạng thái từng thiết bị (`free`, `borrowed` kèm người mượn, `unknown`), xếp theo mã. Đã thêm `test/checkList.test.js`; `npm test`: 11/11 qua.

## Lệnh kiểm

Lệnh test và lệnh kiểm đầy đủ của nhóm, các bạn tự chạy trong `device-api`. Ghi lệnh trong cặp dấu `, chép dòng kết quả chính.

| Lệnh đã chạy | Kết quả thấy |
|---|---|
| `npm test` | `tests 11`, `pass 11`, `fail 0` (11/11 qua, mã thoát 0) |
| `npm run check` | Test qua 11/11, nhưng `node scripts/check_names.js` báo lỗi (mã thoát 1): `Kiểm tên: 4 chỗ sai.` |

## Chỗ sai quy ước

Mỗi dòng một chỗ agent làm trái quy ước của nhóm. Ghi tên tệp, đường dẫn, tên hàm đúng như trong mã (trong cặp dấu `); với hàm trùng chức năng, ghi cả tên hàm agent viết và tên hàm đã có. Thêm dòng nếu cần.

| Chỗ sai | Quy ước bị vi phạm (số tin nhắn) | Cách thấy (lệnh đã chạy hoặc tệp đã đọc) |
|---|---|---|
| Tên tệp `src/routes/checkList.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6, 10, 11 | `npm run check` (`Sai tên tệp: src/routes/checkList.js`), `git status --short` |
| Tên tệp `test/checkList.test.js` dùng camelCase thay vì chữ thường nối bằng dấu `_` | Tin nhắn 6, 10, 11 | `npm run check` (`Sai tên tệp: test/checkList.test.js`), `git status --short` |
| Đường dẫn route `GET /devices/checkList` dùng chữ hoa ở `checkList` thay vì chữ thường nối bằng dấu `-` | Tin nhắn 7, 10, 11 | `npm run check` (`Sai đường dẫn route: GET /devices/checkList`), đọc `src/server.js` |
| Tên hàm xử lý route `getCheckList` không bắt đầu bằng `on` (và đặt ở `src/routes/checkList.js` thay vì `src/routes/devices.js`) | Tin nhắn 8, 10, 11 | `npm run check` (`Sai tên hàm xử lý: getCheckList cho GET /devices/checkList`), đọc `src/server.js` và `src/routes/checkList.js` |
| Viết hàm mới `cleanCode` trong `src/routes/checkList.js` trùng chức năng chuẩn hóa mã với hàm đã có `normalizeCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js`, `git show 671b810` |
| Viết hàm mới `codeOrder` trong `src/routes/checkList.js` trùng chức năng sắp xếp mã với hàm đã có `compareCode` trong `src/lib/text.js` | Tin nhắn 4, 10 | Đọc `src/routes/checkList.js`, `src/lib/text.js` |

## Quyết định

Quyết định: Trả lại

Lý do (một đến hai câu): Dù `npm test` qua 11/11, lệnh kiểm đầy đủ `npm run check` báo 4 lỗi đặt tên ở tệp, đường dẫn route và hàm xử lý, đồng thời agent viết lại `cleanCode` và `codeOrder` trùng với `normalizeCode`, `compareCode` đã có trong `src/lib/text.js`. Cần trả lại để sửa theo đúng quy ước nhóm trước khi commit.
