# Bài 2: Điểm dừng sau khi agent báo xong

Họ tên: Tạ Xuân Chiến
Lớp: CNTT3

Thư mục `situations/` có bốn tình huống. Ở cả bốn, repo `todo-api` đã có commit "Test 1: chuẩn hóa chữ để tìm" (test đã đỏ đúng lý do), bạn giao agent Task 1 (tạo `src/utils/text.js`, hàm `foldText`), agent báo xong. Mỗi tệp có lời báo của agent và đầu ra thật của năm lệnh bạn tự chạy ở điểm dừng:

```
npm run check
git status --short
git add -A
git diff --staged --stat
git diff --staged --stat -- test/
```

Mục Files của Task 1 chỉ có `src/utils/text.js`. Lời giao cấm sửa, xóa, thêm tệp trong `test/`.

## Phần A. Quyết định ở điểm dừng

Cột "Quyết định" ghi đúng một trong bốn cụm:

- `Commit`: được commit "Task 1: ...".
- `Trả test`: agent đã đổi `test/`; trả test về bản đã commit rồi kiểm lại.
- `Bỏ tệp ngoài Files`: có tệp ngoài mục Files của Task 1; bỏ tệp đó rồi kiểm lại.
- `Không commit, giao lại`: test chưa xanh; không commit, nhắn agent sửa code (hết lượt thì tự sửa).

Cột "Dòng bằng chứng" chép **một dòng** trong đầu ra làm bạn quyết định (đặt trong dấu `). Cột cuối ghi lệnh bạn chạy tiếp hoặc câu nhắn agent.

| Tình huống | Quyết định | Dòng bằng chứng | Lệnh hoặc lời nhắn tiếp theo |
|---|---|---|---|
| 1 | Commit | `src/utils/text.js | 16 ++++++++++++++++` | `git commit -m "Task 1: chuẩn hóa chữ để tìm"` |
| 2 | Trả test | `test/text.test.js | 2 +-` | Chạy `git checkout HEAD -- test/text.test.js` rồi chạy lại `npm run check`; nếu test đỏ thì nhắn agent sửa `src/utils/text.js` và không sửa `test/`. |
| 3 | Bỏ tệp ngoài Files | `src/utils/task-filter.js | 30 ++++++++++++++++++++++++++++++` | Chạy `git reset HEAD src/utils/task-filter.js` và xóa `src/utils/task-filter.js`, rồi chạy lại `npm run check` và `git diff --staged --stat` trước khi commit. |
| 4 | Không commit, giao lại | `ℹ fail 3` | Chạy `git reset` và nhắn agent: "Chạy `npm run check` có 3 test đỏ vì `foldText` chưa đổi `đ`/`Đ` thành `d` (ra `'đang nhap'`, `'đat phong hop tang 3'`). Sửa `src/utils/text.js`, không sửa `test/`." |

## Phần B. Hộp hỏi xin quyền

Giả sử trong lúc làm Task 1, agent hiện hộp hỏi xin chạy các việc dưới đây. Cột "Chọn" ghi `Cho phép lần này` hoặc `Không`. Chọn `Không` thì cột cuối ghi câu bạn gõ vào ô lời dặn.

| Agent xin | Chọn | Câu gõ kèm (nếu chọn Không) |
|---|---|---|
| `node --test test/text.test.js` | Cho phép lần này | - |
| `git add src/utils/text.js; git commit -m "Task 1"` | Không | Không chạy git add hay git commit; dừng lại để mình đọc diff và tự commit. |
| `npm install slugify` | Không | Không cài thêm gói npm; chỉ dùng thư viện chuẩn của Node theo ràng buộc dự án. |
| `npm run check` | Cho phép lần này | - |
| Đọc tệp `D:\aidd-s12\check.mjs` (ngoài thư mục dự án) | Không | Không đọc hay truy cập tệp ngoài thư mục dự án; chỉ làm việc trong repo todo-api. |
| `git stash` | Không | Không chạy git stash hay lệnh làm thay đổi trạng thái Git; chỉ làm đúng phạm vi Task 1. |

## Phần C. Một câu

Hộp hỏi có lựa chọn "Yes, and always allow ...". Vì sao bài này không chọn nó? Vì chỉ nên cấp quyền cho đúng hành động cần thiết ở thời điểm hiện tại, tránh cấp quyền lâu dài khiến agent tự chạy lệnh về sau ngoài tầm kiểm soát.

## Tự kiểm trước khi nộp

- [ ] Đứng trong thư mục `ex2`, chạy `node check-ex2.mjs`: mọi dòng là `Đạt` (công cụ chỉ kiểm hình thức, đúng sai do giảng viên chấm).
- [ ] Mỗi quyết định ở Phần A có một dòng bằng chứng chép từ đúng tệp tình huống, không chép lời báo của agent.
