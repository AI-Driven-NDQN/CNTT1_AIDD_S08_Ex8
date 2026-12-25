# Plan: Tìm kiếm và lọc danh sách việc (`GET /tasks`)

**Spec:** `docs/specs/task-search-filter.md`

### Task 1: Chuẩn hóa chuỗi tìm kiếm trong `src/utils/input.js`

**Files:**
- Modify: `src/utils/input.js`

**Interfaces:**
- Consumes: `cleanTitle(text)` trong `src/utils/input.js`
- Produces: `foldText(text)` xuất từ `src/utils/input.js`, bỏ khoảng trắng thừa, đổi chữ thường, bỏ dấu tiếng Việt và đổi `đ`/`Đ` thành `d`; trả về `""` nếu rỗng hoặc không phải chuỗi.

- [ ] **Step 1:** Thêm `foldText(text)` dùng `cleanTitle(text)` rồi `.normalize('NFD').replace(/[\u0300-\u036f]/g, '').replace(/[đĐ]/g, 'd').toLowerCase()`.
- [ ] **Step 2:** Kiểm tra `foldText` với chữ hoa thường, dấu tiếng Việt, chữ `đ`, khoảng trắng thừa và chuỗi rỗng.

Run: `node -e "const {foldText}=require('./src/utils/input'); console.log(JSON.stringify([foldText('  ĐĂNG   Nhập '), foldText('Đặt phòng'), foldText('   ')]))"`
Expected: `["dang nhap","dat phong",""]`, mã thoát `0`.

### Task 2: Kiểm tra và phân tích tham số query `GET /tasks`

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag`, `foldText` (Task 1) từ `src/utils/input.js`; `isValidDate` từ `src/utils/date.js`
- Produces: `parseTaskFilter(query)` trong `src/routes/tasks.js` trả về `{ filter }` hoặc `{ error }` (cho mã 400 `INVALID_QUERY`).

- [ ] **Step 1:** Kiểm tra mọi khóa trong `query` phải nằm trong `['q', 'done', 'assignee_id', 'due_from', 'due_to']`; gặp khóa lạ thì trả `{ error }`.
- [ ] **Step 2:** Kiểm tra giá trị `done` (`parseFlag`), `assignee_id` (`parseId`), `due_from`/`due_to` (`isValidDate`), và `due_from <= due_to`.
- [ ] **Step 3:** Kiểm tra hàm `parseTaskFilter` bằng lệnh Node.

Run: `npm test`
Expected: `6/6` test hiện có qua hết, mã thoát `0`.

### Task 3: Cập nhật `handleListTasks` lọc theo 5 tham số

**Files:**
- Modify: `src/routes/tasks.js`

**Interfaces:**
- Consumes: `foldText` (Task 1), `parseTaskFilter` (Task 2)
- Produces: `handleListTasks` trả HTTP 200 với mảng việc thỏa mọi bộ lọc (loại `due_date: null` khi có `due_from`/`due_to`), hoặc HTTP 400 `INVALID_QUERY`.

- [ ] **Step 1:** Gọi `parseTaskFilter(query)` trong `handleListTasks`; nếu có `error` thì gọi `sendError(res, 400, 'INVALID_QUERY', error)`.
- [ ] **Step 2:** Lọc lần lượt theo `q`, `assignee_id`, `done`, `due_from`, `due_to` và trả về JSON.
- [ ] **Step 3:** Chạy `scripts/try-request.js` kiểm tra các nhóm tiêu chí tìm kiếm, lọc kết hợp và báo lỗi.

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập" && node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=dat phong" && node scripts/try-request.js GET "/tasks?q=  đăng   nhập " && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=thanh toán"`
Expected: `q=đăng nhập`, `q=ĐĂNG Nhập`, `q=dang nhap`, `q=  đăng   nhập ` trả HTTP 200 với việc `#1`, `#5`; `q=dat phong` trả `#4`; `q=` trả đủ 6 việc `#1`..`#6`; `q=thanh toán` trả `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=3" && node scripts/try-request.js GET "/tasks?assignee_id=3&done=false" && node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-31" && node scripts/try-request.js GET "/tasks?assignee_id=9"`
Expected: Lần lượt trả HTTP 200 với `#1,#5`; `#5`; `#3`; `#2,#3,#5`; `#1,#2,#3,#5,#6`; và `[]`.

Run: `node scripts/try-request.js GET "/tasks?assignee_id=abc" ; node scripts/try-request.js GET "/tasks?due_from=2026-02-30" ; node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10" ; node scripts/try-request.js GET "/tasks?assignee_id=" ; node scripts/try-request.js GET "/tasks?assignee=3" ; node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: Cả 6 lệnh đều trả HTTP 400 với mã lỗi `INVALID_QUERY`.

### Task 4: Cập nhật `docs/api.md` và viết test tự động

**Files:**
- Modify: `docs/api.md`
- Create: `test/tasks-search-filter.test.js`

**Interfaces:**
- Consumes: `handleListTasks` (Task 3)
- Produces: Tài liệu `docs/api.md` cập nhật dòng `GET /tasks` và bộ test trong `test/tasks-search-filter.test.js`.

- [ ] **Step 1:** Cập nhật dòng `GET /tasks` trong `docs/api.md` ghi đủ 5 tham số `q`, `assignee_id`, `done`, `due_from`, `due_to` và lỗi `400 INVALID_QUERY`.
- [ ] **Step 2:** Viết `test/tasks-search-filter.test.js` dùng `startApp` kiểm tra toàn bộ 19 tiêu chí của spec.
- [ ] **Step 3:** Chạy `npm run check` và kiểm tra `git status --short data/`.

Run: `npm run check && git status --short data/`
Expected: `Kiểm tên: 0 lỗi.`, toàn bộ test qua hết, `git status --short data/` không in gì.
