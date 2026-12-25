# Chưa nộp quỹ Implementation Plan

> Plan lập từ spec đã duyệt. Làm xong một task thì dừng để Nam đọc diff, không tự commit.

**Goal:** Thêm lệnh `node src/app.js unpaid <YYYY-MM>` in danh sách thành viên đang trong nhóm chưa nộp đủ quỹ của một tháng để chị Linh nhắn nhắc.

**Architecture:** Tạo `src/dues.js` chứa hàm `unpaidLines(entries, members, month)` trả về mảng dòng cần in. `src/app.js` chỉ đọc đối số, kiểm tra tháng bằng `parseMonth`, gọi hàm, in kết quả và đặt mã thoát. Dữ liệu trong `data/` chỉ đọc.

**Tech Stack:** Node 22, CommonJS (không thêm gói npm).

**Spec:** `docs/specs/unpaid-dues.md`

## Global Constraints

- CommonJS (`require`, `module.exports`).
- Dùng lại `parseMonth`, `monthLabel` (`src/month.js`), `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Lỗi in bằng `console.error`, mã thoát 1.
- Không sửa `data/`, không cài thêm gói npm, không tự commit.

---

### Task 1: Tạo `src/dues.js` tính danh sách người chưa nộp đủ quỹ

**Files:**
- Create: `src/dues.js`

**Interfaces:**
- Consumes: `monthLabel` (`src/month.js`), `entriesOfMonth`, `MONTHLY_DUES` (`src/ledger.js`), `vnd` (`src/format.js`), `samePerson` (`src/people.js`).
- Produces: `unpaidLines(entries, members, month) -> string[]`.

- [ ] **Step 1: Cài đặt `unpaidLines` trong `src/dues.js`**

  - Lọc các khoản của tháng bằng `entriesOfMonth(entries, month)`, chỉ giữ khoản nộp (`amount > 0`).
  - Nếu không có khoản nộp nào trong tháng, trả `['Tháng ' + monthLabel(month) + ' chưa có khoản nộp nào trong sổ quỹ.']`.
  - Duyệt `members` có `active === true` theo đúng thứ tự trong `data/members.json`; cộng dồn các khoản nộp có tên khớp bằng `samePerson`.
  - Thu thập những người có `paid < MONTHLY_DUES`, ghi số còn thiếu `MONTHLY_DUES - paid`.
  - Nếu danh sách thiếu rỗng, trả `['Tháng ' + monthLabel(month) + ': mọi người đã nộp đủ.']`.
  - Ngược lại, trả dòng đầu `` `Tháng ${monthLabel(month)}: ${owing.length} người chưa nộp đủ (mức ${vnd(MONTHLY_DUES)})` `` và mỗi người một dòng `` `- ${name}: còn thiếu ${vnd(missing)}` ``.

- [ ] **Step 2: Kiểm tra trực tiếp hàm `unpaidLines`**

Run: `node -e "const { unpaidLines } = require('./src/dues'); const { loadEntries, loadMembers } = require('./src/ledger'); const { parseMonth } = require('./src/month'); console.log(unpaidLines(loadEntries(), loadMembers(), parseMonth('2026-11')).join('\n'))"`
Expected: in đúng 3 dòng, mã thoát 0:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

---

### Task 2: Nối lệnh `unpaid` vào `src/app.js` và kiểm tháng đủ, tháng thiếu

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: Task 1 (`unpaidLines` từ `src/dues.js`), `parseMonth` (`src/month.js`), `loadEntries`, `loadMembers` (`src/ledger.js`).
- Produces: lệnh `node src/app.js unpaid <YYYY-MM>` in kết quả ra `stdout`, báo lỗi ra `stderr` khi thiếu tháng hoặc sai dạng, cập nhật câu báo lệnh không tồn tại thành `Các lệnh: total, unpaid`.

- [ ] **Step 1: Thêm nhánh `command === 'unpaid'` trong `src/app.js`**

  - Nếu `monthText === undefined`: `console.error('Cách dùng: node src/app.js unpaid <YYYY-MM>'); return 1;`.
  - Gọi `const month = parseMonth(monthText);`; nếu `!month`: `console.error(\`Tháng không hợp lệ: ${monthText} (cần dạng YYYY-MM, ví dụ 2026-11)\`); return 1;`.
  - Ngược lại in từng dòng của `unpaidLines(loadEntries(), loadMembers(), month)` bằng `console.log` và trả `0`.
  - Giữ nguyên nhánh `command === 'total'`.

- [ ] **Step 2: Kiểm tháng có người nộp thiếu (2026-11)**

Run: `node src/app.js unpaid 2026-11`
Expected: mã thoát 0, in ra:
```text
Tháng 11/2026: 2 người chưa nộp đủ (mức 100.000 đ)
- Nam: còn thiếu 100.000 đ
- Hà: còn thiếu 50.000 đ
```

- [ ] **Step 3: Kiểm tháng mọi người đã nộp đủ (2026-10)**

Run: `node src/app.js unpaid 2026-10`
Expected: mã thoát 0, in ra:
```text
Tháng 10/2026: mọi người đã nộp đủ.
```

---

### Task 3: Kiểm tháng chưa có khoản nộp và hai trường hợp lỗi đầu vào

**Files:**
- Modify: `src/app.js`

**Interfaces:**
- Consumes: Task 1 (`unpaidLines`), Task 2 (nhánh `unpaid` trong `src/app.js`).
- Produces: xác nhận đúng đầu ra và mã thoát cho tháng trống và đối số tháng không hợp lệ.

- [ ] **Step 1: Kiểm tháng chưa có khoản nộp nào trong sổ (2026-12)**

Run: `node src/app.js unpaid 2026-12`
Expected: mã thoát 0, in ra:
```text
Tháng 12/2026 chưa có khoản nộp nào trong sổ quỹ.
```

- [ ] **Step 2: Kiểm thiếu tháng**

Run: `node src/app.js unpaid`
Expected: mã thoát 1, in ra:
```text
Cách dùng: node src/app.js unpaid <YYYY-MM>
```

- [ ] **Step 3: Kiểm tháng sai dạng**

Run: `node src/app.js unpaid 2026-13`
Expected: mã thoát 1, in ra:
```text
Tháng không hợp lệ: 2026-13 (cần dạng YYYY-MM, ví dụ 2026-11)
```

---

### Task 4: Kiểm hồi quy phần cũ và dữ liệu `data/`

**Files:**
- Test: `test/total.test.js`

**Interfaces:**
- Consumes: Task 1, Task 2, Task 3.
- Produces: xác nhận 6 test cũ qua hết, `total` không đổi và `data/` nguyên vẹn.

- [ ] **Step 1: Chạy bộ test có sẵn**

Run: `npm test`
Expected: mã thoát 0, in `tests 6`, `pass 6`, `fail 0`.

- [ ] **Step 2: Kiểm lệnh `total` và trạng thái thư mục `data/`**

Run: `node src/app.js total 2026-11`
Expected: mã thoát 0, in ra:
```text
Tháng 11/2026: thu 300.000 đ, chi 120.000 đ (5 khoản)
```

Run: `git status --short data/`
Expected: mã thoát 0, không in dòng nào (thư mục `data/` không bị thay đổi).
