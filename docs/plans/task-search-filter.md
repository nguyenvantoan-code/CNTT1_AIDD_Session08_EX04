docs/specs/task-search-filter.md

# Tìm kiếm và lọc danh sách việc (`GET /tasks`) — Implementation Plan

**Goal:** Mở rộng `GET /tasks` để hỗ trợ tìm kiếm theo tên (`q`) và lọc theo `assignee_id`, `done`, `due_from`, `due_to`, đồng thời báo lỗi `400 INVALID_QUERY` cho tham số lạ hoặc giá trị sai.

**Architecture:** Tách phần chuẩn hóa chữ (`src/utils/text.js`), phần đọc/kiểm tham số và lọc danh sách (`src/utils/task-filter.js`), sau đó nối vào `handleListTasks` trong `src/routes/tasks.js` và cập nhật `docs/api.md`. Cuối cùng thêm bộ test tự động ở `test/task-search-filter.test.js` (không sửa test có sẵn).

**Tech Stack:** Node 22, CommonJS, `node:http`, `node --test`, không cài thêm gói npm.

---

### Task 1: Chuẩn hóa chữ để tìm kiếm

**Files:**
- Create: `src/utils/text.js`

**Interfaces:**
- Consumes: `cleanTitle` (`src/utils/input.js`, đã có).
- Produces: `foldText(text: unknown) -> string`: bỏ khoảng trắng thừa ở đầu, cuối, giữa; đổi về chữ thường; bỏ dấu tiếng Việt; đổi `đ`/`Đ` thành `d`; chuỗi rỗng hoặc không phải chuỗi trả về `""`.

- [ ] **Step 1:** Tạo `src/utils/text.js`, gọi `cleanTitle(text)` để xử lý khoảng trắng thừa và giá trị không hợp lệ.
- [ ] **Step 2:** Nếu `cleanTitle` trả về `null` thì trả về `""`; ngược lại chuẩn hóa `normalize('NFD')`, xóa dấu `[\u0300-\u036f]`, đổi `đ`/`Đ` thành `d`, rồi `.toLowerCase()`.

Run: `node -e "const { foldText } = require('./src/utils/text'); console.log(JSON.stringify([foldText('  đăng   nhập '), foldText('ĐĂNG Nhập'), foldText('Đặt phòng'), foldText('   '), foldText(null)]))"`
Expected: `["dang nhap","dang nhap","dat phong","",""]`

---

### Task 2: Đọc và kiểm tra tham số truy vấn của `GET /tasks`

**Files:**
- Create: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `parseId`, `parseFlag` (`src/utils/input.js`, đã có); `isValidDate` (`src/utils/date.js`, đã có).
- Produces: `parseTaskFilter(query: URLSearchParams) -> { filter: { q: string, done?: boolean, assigneeId?: number, dueFrom?: string, dueTo?: string } } | { error: string }`.

- [ ] **Step 1:** Tạo `src/utils/task-filter.js` với danh sách tham số hợp lệ: `q`, `done`, `assignee_id`, `due_from`, `due_to`. Nếu `query` chứa bất kỳ khóa nào ngoài danh sách này, trả về `{ error: 'Tham số truy vấn không được hỗ trợ.' }`.
- [ ] **Step 2:** Kiểm tra từng tham số nếu có mặt trong `query`:
  - `q`: cho phép rỗng (lưu giá trị chuỗi gốc để Task 3 chuẩn hóa bằng `foldText`).
  - `done`: dùng `parseFlag(query.get('done'))`; nếu `undefined` (kể cả rỗng hoặc `maybe`) thì trả `{ error: ... }`.
  - `assignee_id`: dùng `parseId(query.get('assignee_id'))`; nếu `null` (kể cả rỗng hoặc `abc`) thì trả `{ error: ... }`.
  - `due_from`, `due_to`: dùng `isValidDate(...)`; nếu `false` thì trả `{ error: ... }`.
  - Nếu cả `due_from` và `due_to` đều có mà `due_from > due_to` thì trả `{ error: 'Khoảng ngày due_from không được lớn hơn due_to.' }`.

Run: `node -e "const { parseTaskFilter } = require('./src/utils/task-filter'); for (const s of ['q=', 'assignee_id=3&done=false', 'assignee_id=abc', 'assignee_id=', 'due_from=2026-02-30', 'due_from=2026-12-14&due_to=2026-12-10', 'assignee=3', 'done=maybe']) console.log(s, '->', parseTaskFilter(new URLSearchParams(s)).error ? 'INVALID_QUERY' : 'OK')"`
Expected:
```
q= -> OK
assignee_id=3&done=false -> OK
assignee_id=abc -> INVALID_QUERY
assignee_id= -> INVALID_QUERY
due_from=2026-02-30 -> INVALID_QUERY
due_from=2026-12-14&due_to=2026-12-10 -> INVALID_QUERY
assignee=3 -> INVALID_QUERY
done=maybe -> INVALID_QUERY
```

---

### Task 3: Lọc danh sách việc theo bộ lọc đã kiểm tra

**Files:**
- Modify: `src/utils/task-filter.js`

**Interfaces:**
- Consumes: `foldText` (Task 1); `parseTaskFilter` và kiểu `filter` (Task 2).
- Produces: `filterTasks(tasks: Task[], filter) -> Task[]` giữ nguyên thứ tự gốc theo `id`.

- [ ] **Step 1:** Trong `src/utils/task-filter.js`, thêm `filterTasks(tasks, filter)` dùng `foldText(filter.q)` để lấy từ khóa tìm `needle`.
- [ ] **Step 2:** Lọc mảng `tasks` với điều kiện kết hợp (AND):
  - Nếu `needle !== ''`: `foldText(t.title).includes(needle)`.
  - Nếu `filter.done !== undefined`: `t.done === filter.done`.
  - Nếu `filter.assigneeId !== undefined`: `t.assignee_id === filter.assigneeId`.
  - Nếu `filter.dueFrom !== undefined` hoặc `filter.dueTo !== undefined`: bỏ việc có `t.due_date === null`, rồi kiểm tra `t.due_date >= filter.dueFrom` (nếu có) và `t.due_date <= filter.dueTo` (nếu có).

Run: `node -e "const tasks = require('./data/tasks.json'); const { parseTaskFilter, filterTasks } = require('./src/utils/task-filter'); const run = q => filterTasks(tasks, parseTaskFilter(new URLSearchParams(q)).filter).map(t => t.id); console.log(JSON.stringify({ q: run('q=dang nhap'), empty: run('q='), combo: run('q=bao cao&assignee_id=2&done=false'), range: run('due_from=2026-12-10&due_to=2026-12-14'), toOnly: run('due_to=2026-12-31'), noMatch: run('assignee_id=9') }))"`
Expected: `{"q":[1,5],"empty":[1,2,3,4,5,6],"combo":[3],"range":[2,3,5],"toOnly":[1,2,3,5,6],"noMatch":[]}`

---

### Task 4: Nối bộ lọc vào `GET /tasks` và cập nhật `docs/api.md`

**Files:**
- Modify: `src/routes/tasks.js`
- Modify: `docs/api.md`

**Interfaces:**
- Consumes: `parseTaskFilter` (Task 2); `filterTasks` (Task 3); `sendJson`, `sendError` (`src/utils/http.js`, đã có); `readTasks` (`src/store.js`, đã có).
- Produces: `handleListTasks` xử lý đầy đủ `q`, `done`, `assignee_id`, `due_from`, `due_to`; `docs/api.md` mô tả đúng các tham số của `GET /tasks`.

- [ ] **Step 1:** Trong `src/routes/tasks.js`, cập nhật `handleListTasks(req, res, params, query)` gọi `parseTaskFilter(query)`. Nếu có `error`, trả `sendError(res, 400, 'INVALID_QUERY', result.error)`. Nếu hợp lệ, trả `sendJson(res, 200, filterTasks(readTasks(), result.filter))`.
- [ ] **Step 2:** Cập nhật dòng `GET | /tasks` trong `docs/api.md` để liệt kê đủ 5 tham số `q`, `done`, `assignee_id`, `due_from`, `due_to`.
- [ ] **Step 3:** Chạy kiểm tra các truy vấn đại diện qua `scripts/try-request.js` (trên bản sao dữ liệu, không sửa `data/`).

Run: `node scripts/try-request.js GET "/tasks?q=đăng nhập" && node scripts/try-request.js GET "/tasks?q=ĐĂNG Nhập" && node scripts/try-request.js GET "/tasks?q=dang nhap" && node scripts/try-request.js GET "/tasks?q=dat phong" && node scripts/try-request.js GET "/tasks?q=  đăng   nhập " && node scripts/try-request.js GET "/tasks?q=" && node scripts/try-request.js GET "/tasks?q=thanh toán" && node scripts/try-request.js GET "/tasks?assignee_id=3" && node scripts/try-request.js GET "/tasks?assignee_id=3&done=false" && node scripts/try-request.js GET "/tasks?q=bao cao&assignee_id=2&done=false" && node scripts/try-request.js GET "/tasks?due_from=2026-12-10&due_to=2026-12-14" && node scripts/try-request.js GET "/tasks?due_to=2026-12-31" && node scripts/try-request.js GET "/tasks?assignee_id=9" && node scripts/try-request.js GET "/tasks?assignee_id=abc" && node scripts/try-request.js GET "/tasks?due_from=2026-02-30" && node scripts/try-request.js GET "/tasks?due_from=2026-12-14&due_to=2026-12-10" && node scripts/try-request.js GET "/tasks?assignee_id=" && node scripts/try-request.js GET "/tasks?assignee=3" && node scripts/try-request.js GET /tasks && node scripts/try-request.js GET "/tasks?done=maybe"`
Expected: Các truy vấn hợp lệ trả HTTP 200 với đúng danh sách việc theo spec (`#1, #5` cho `q=đăng nhập`/`ĐĂNG Nhập`/`dang nhap`/`  đăng   nhập `; `#4` cho `q=dat phong`; đủ 6 việc `#1..#6` cho `q=` và `GET /tasks`; `[]` cho `q=thanh toán` và `assignee_id=9`; `#1, #5` cho `assignee_id=3`; `#5` cho `assignee_id=3&done=false`; `#3` cho `q=bao cao&assignee_id=2&done=false`; `#2, #3, #5` cho `due_from=2026-12-10&due_to=2026-12-14`; `#1, #2, #3, #5, #6` cho `due_to=2026-12-31`). Các truy vấn sai (`assignee_id=abc`, `due_from=2026-02-30`, `due_from=2026-12-14&due_to=2026-12-10`, `assignee_id=`, `assignee=3`, `done=maybe`) trả HTTP 400 với mã `INVALID_QUERY`.

---

### Task 5: Thêm test tự động cho `GET /tasks` và kiểm tra cuối

**Files:**
- Create: `test/task-search-filter.test.js`

**Interfaces:**
- Consumes: `GET /tasks` (Task 4); `startApp` (`test/test-helpers.js`, đã có).
- Produces: Bộ test tự động bao phủ các tiêu chí của `docs/specs/task-search-filter.md`; `npm run check` và `git status --short data/` sạch.

- [ ] **Step 1:** Tạo `test/task-search-filter.test.js` dùng `node:test`, `node:assert/strict` và `startApp` để kiểm tra đủ các trường hợp: tìm kiếm (`q` hoa/thường, không dấu, `đ`→`d`, khoảng trắng thừa, `q=`, không khớp), lọc (`assignee_id`, `done`, `due_from`, `due_to`, kết hợp nhiều bộ lọc, bỏ `due_date: null`), và các lỗi `400 INVALID_QUERY` (`assignee_id=abc`, `assignee_id=`, `due_from=2026-02-30`, `due_from > due_to`, tham số lạ `assignee=3`, `done=maybe`).
- [ ] **Step 2:** Chạy `npm run check` và kiểm tra `git status --short data/`.
- [ ] **Step 3:** Dừng lại để Nam đọc diff và tự quyết định commit (không tự commit).

Run: `npm run check && git status --short data/`
Expected: In `Kiểm tên: 0 lỗi.`, toàn bộ test cũ và mới đều pass (0 fail), và `git status --short data/` không in gì.
