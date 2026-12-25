# So sánh plan tự viết và plan của agent

Mức AI: AI-0 (tự viết, không nhờ AI). Phần Nâng cao.

Lấy số bằng lệnh `node check.mjs compare-plans <repo>` (đứng ở thư mục chứa `check.mjs`), chép đúng số vào bảng.

## 1. Bảng số liệu

| Tiêu chí | Plan tự viết | Plan của agent |
|---|---|---|
| Số task | 4 | 4 |
| Task có lệnh kiểm và kết quả mong đợi | 4 | 4 |
| Task kiểm mơ hồ hoặc không có lệnh kiểm | 0 | 0 |
| Tham chiếu tới task chưa làm (sai thứ tự) | 0 | 0 |
| Tiêu chí của spec có lệnh kiểm trong plan | 19/19 | 16/19 |
| Số dòng của plan | 73 | 160 |

## 2. Từng điểm khác nhau

Mỗi điểm khác một dòng (ít nhất 2 dòng): plan nào tốt hơn ở điểm đó, dẫn tên task cụ thể.

| Điểm khác (tiêu chí, tự viết, agent) | Task cụ thể | Giải thích |
|---|---|---|
| Độ phủ tiêu chí spec (19/19 so với 16/19) | Plan tự viết: `Task 3: Cập nhật handleListTasks lọc theo 5 tham số` vs Plan agent: `Task 4: Nối vào GET /tasks và cập nhật docs/api.md` | Plan tự viết kiểm đủ cả 19 tiêu chí qua `try-request.js` (kể cả `assignee_id=9`, `due_to=2026-12-31`, `assignee_id=abc`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `assignee_id=`), còn plan agent bỏ sót 3 tiêu chí HTTP end-to-end ở Task 4 và chỉ kiểm một phần ở tầng hàm nội bộ. |
| Mức độ chi tiết quy định câu lỗi và review focus (73 dòng so với 160 dòng) | Plan agent: `Task 2: Đọc và kiểm tham số tìm, lọc` và mục `Review Focus` vs Plan tự viết: `Task 2: Kiểm tra và phân tích tham số query GET /tasks` | Plan của agent tốt hơn ở việc ghi rõ câu thông báo lỗi cụ thể cho từng trường hợp `INVALID_QUERY`, tách riêng `src/utils/task-filter.js`, và có mục `Review Focus` nhắc trước các bẫy như chữ `đ`/`Đ` và `due_date: null`. |
| Phạm vi kiểm thử tự động | Plan tự viết: `Task 4: Cập nhật docs/api.md và viết test tự động` vs Plan agent: `Task 4: Nối vào GET /tasks và cập nhật docs/api.md` | Plan tự viết có bước tạo `test/tasks-search-filter.test.js` để giữ hồi quy lâu dài, trong khi plan của agent chỉ cập nhật `docs/api.md` và chạy `npm run check` với 6 test cũ. |

## 3. Kết luận

Từ 3 đến 5 câu, mỗi câu một gạch đầu dòng và dẫn ít nhất một con số trong bảng mục 1. Có một câu nói lần sau mình tự viết plan sẽ làm khác điều gì.

- Cả hai bản đều chia thành 4 task với 4/4 task có lệnh kiểm và kết quả mong đợi cụ thể, không có task nào kiểm mơ hồ (0) hay tham chiếu sai thứ tự (0).
- Plan tự viết gọn hơn (73 dòng so với 160 dòng của agent) và đạt độ phủ tiêu chí spec cao hơn (19/19 tiêu chí có lệnh kiểm so với 16/19 của agent).
- Tuy nhiên, bản 160 dòng của agent chi tiết hơn về cấu trúc module, hợp đồng kiểu dữ liệu `filter`, và câu báo lỗi cụ thể cho từng trường hợp đầu vào sai.
- Lần sau mình tự viết plan sẽ bổ sung mục `Review Focus` và ghi rõ câu thông báo lỗi, kiểu trả về cụ thể của từng hàm ngay trong các task như cách agent đã làm, đồng thời vẫn giữ độ phủ 19/19 tiêu chí của spec.
