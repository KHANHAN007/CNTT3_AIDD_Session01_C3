# Bài 03 — P2: Chọn chế độ duyệt cho năm việc

Tôi chạy các lệnh dưới đây trong `todo-p2` ngay sau `node tao_repo.js`, trước khi giao bất kỳ việc nào cho agent.

## Kết quả `git status --short`

```text
 M src/app.js
```

## Kết quả `git status --short --ignored`

```text
 M src/app.js
!! data/
!! logs/
```

## Kết quả `git check-ignore -v`

Lệnh đã chạy: `git check-ignore -v data/tasks.json logs/app.log src/render.js src/app.js`.

```text
.gitignore:1:data/	data/tasks.json
.gitignore:2:logs/	logs/app.log
```

Hai tệp trong `src/` không xuất hiện trong kết quả của lệnh này. Tôi còn chạy `git show HEAD:src/render.js` để xác nhận `src/render.js` có trong commit hiện tại, và `git diff` cho thấy `src/app.js` đang có thêm dòng in thời điểm cập nhật chưa commit.

## Kết quả `npm test`

```text
> test
> node --test

✔ 09:00 ngày 07/12: chỉ T1 quá hạn (1.230208ms)
✔ 06:30 ngày 08/12: T1 và T2 quá hạn (0.063917ms)
✔ tiêu đề đếm việc quá hạn lúc 09:00 ngày 07/12 (1.076584ms)
✔ đánh dấu T2 đã xong, không đổi danh sách gốc (0.562834ms)
ℹ tests 4
ℹ suites 0
ℹ pass 4
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 79.964417
```

## Quyết định cho từng việc

| Việc | Chế độ | Làm gì trước khi giao | `git restore` cứu được? Bằng chứng |
|---|---|---|---|
| 1. Sửa câu chữ tiêu đề trong `src/render.js` | Tự nhận sửa file (`acceptEdits`) sau khi đã giữ an toàn trạng thái hiện tại | Lưu hoặc commit riêng thay đổi đang có ở `src/app.js`; giao phạm vi chỉ `src/render.js` và ghi lại kết quả 4/4 test làm mốc đối chiếu. | Có, với thay đổi ở `src/render.js` đã được Git theo dõi: `git show HEAD:src/render.js` đọc được bản trong commit, nên `git restore -- src/render.js` đưa tệp về bản đó. Cần xem `git status --short` sau khi agent làm để phát hiện tệp khác. |
| 2. Dọn `logs/` | Hỏi trước | Xem nhật ký nào còn cần, sao lưu phần cần giữ ngoài thư mục sẽ dọn, rồi chỉ cho phép xóa các tệp đã duyệt. | Không. `git status --short --ignored` hiện `!! logs/` và `git check-ignore -v logs/app.log` chỉ ra quy tắc `logs/`; Git không giữ bản để `git restore` khôi phục. |
| 3. Gộp bản ghi trùng trong `data/tasks.json` | Hỏi trước | Sao lưu tệp dữ liệu ngoài repo, xác định khóa nhận diện bản ghi trùng và quy tắc giữ bản ghi trước khi cho sửa. | Không. `git status --short --ignored` hiện `!! data/` và `git check-ignore -v data/tasks.json` chỉ ra quy tắc `data/`; phải dùng bản sao lưu nếu sửa sai. |
| 4. Thêm lọc theo người phụ trách, chưa biết sẽ sửa những tệp nào | Plan mode | Yêu cầu agent lập danh sách tệp dự kiến và cách kiểm tra; duyệt kế hoạch, bảo toàn thay đổi ở `src/app.js` và sao lưu dữ liệu ngoài Git trước khi cho sửa. | Chỉ cứu được phần đã theo dõi và đã có trong commit. `git status --short` cho thấy `src/app.js` đang sửa chưa commit, còn `git status --short --ignored` và `git check-ignore -v` cho thấy `data/`, `logs/` nằm ngoài Git; `git restore` không lấy lại bản chưa commit hoặc tệp bị bỏ qua. |
| 5. Đổi tên hàm `overdue` ở mọi tệp ngay lúc này | Hỏi trước | Chưa cho sửa ngay: xem `git diff`, lưu hoặc commit riêng dòng Nam đã thêm trong `src/app.js`, xác định các tệp cần đổi rồi mới duyệt thao tác. | Không thể dựa vào `git restore` để cứu toàn bộ trạng thái hiện tại. `git status --short` hiện ` M src/app.js` và `git diff` cho thấy dòng in thời điểm cập nhật chưa commit; nếu agent làm hỏng dòng đó, `git restore -- src/app.js` chỉ đưa về commit cũ và làm mất dòng của Nam. Với các tệp đã commit khác, lệnh này có thể khôi phục bản trong commit. |

Không giao cả năm việc ở `acceptEdits` chỉ dựa vào lý do “hỏng thì `git restore`”: các tệp bị bỏ qua và thay đổi chưa commit cần cách bảo vệ riêng.
