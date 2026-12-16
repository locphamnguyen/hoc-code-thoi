# Story 01: API thêm và xem ghi chú khách

> VÍ DỤ — không phải chức năng thật.

Status: Draft
Baseline: —
Review-loop: 0
Followup-review: —
Refs: #12
Phụ thuộc: không

## Bối cảnh
Epic 1 của "Sổ ghi chú khách hàng". Tạo bảng `customer_notes` và hai endpoint GET/POST cho ghi chú của một khách,
đúng phạm vi tổ chức và quyền khách. story-02 (giao diện) sẽ gọi hai endpoint này.

## Tiêu chí chấp nhận (AC)
- [ ] AC1: Given user có quyền sửa khách A · When `POST /api/customers/A/notes {"body":"Hẹn gọi lại thứ Hai"}` · Then 201, response có `id`, `body`, `authorName` của user, `createdAt`; `GET` ngay sau đó trả ghi chú này ở vị trí đầu.
- [ ] AC2: Given `body` là `""` hoặc `"   "` · When POST · Then 400 `{ "error": "Ghi chú không được để trống" }`, bảng không thêm dòng.
- [ ] AC3: Given `body` dài 2.001 ký tự · When POST · Then 400 `{ "error": "Ghi chú tối đa 2.000 ký tự" }`. `body` đúng 2.000 ký tự ⇒ 201.
- [ ] AC4: Given user chỉ có quyền xem khách A · When POST · Then 403, bảng không thêm dòng.
- [ ] AC5: Given khách B thuộc tổ chức khác · When GET hoặc POST trên khách B · Then 404, không lộ ghi chú nào.
- [ ] AC6: Given khách A có 60 ghi chú · When GET · Then trả đúng 50 ghi chú, `createdAt` giảm dần.
- [ ] AC7: Given một POST thành công có `body` "SĐT mới 0900000000" · When đọc log của request · Then log không chứa chuỗi `body`.

## Dev Notes (ngữ cảnh trích sẵn)
- Module: `src/modules/customers/`. Theo mẫu của `orders.route.ts` → `orders.service.ts` → `orders.repository.ts` cùng thư mục.
- Kiểm quyền: gọi `assertCustomerVisible(user, customerId)` (GET) và `assertCustomerEditable(user, customerId)` (POST) trong `customer.access.ts`
  **ở service, trước** mọi truy vấn ghi chú. Hàm ném `NotFoundError` khi khác org (⇒ 404) và `ForbiddenError` khi không quyền (⇒ 403); middleware lỗi đã map sẵn.
- `org_id`, `author_id` lấy từ `req.user` (middleware `requireAuth`). **Không** đọc từ body.
- SQL tham số hoá qua `db.query(sql, params)` như `orders.repository.ts`. Mọi câu có `WHERE org_id = $1`.
- `authorName`: JOIN `users.display_name`.
- Luật `CLAUDE.md` áp dụng: phân quyền theo org · SQL tham số hoá · không lộ bí mật/dữ liệu cá nhân trong log · module tách bạch (route không gọi DB).
- Logger: `logger.info({ noteId, customerId }, 'note created')` — không truyền `body`.
- Giả định cần kiểm: `rg -n 'assertCustomer' src/modules/` chỉ ra `customer.access.ts` + nơi gọi. Khác ⇒ Blocked.

## Việc kỹ thuật theo tầng
1. DB: migration `customer_notes` theo `architecture.md` (cột, FK, CHECK, index). Đặt số migration kế tiếp sau số lớn nhất trên `main`.
2. Repository `notes.repository.ts`: `insertNote(orgId, customerId, authorId, body)`, `listNotes(orgId, customerId, limit = 50)`.
3. Service `notes.service.ts`: `addNote(user, customerId, body)` (trim, kiểm 1–2.000, kiểm quyền sửa), `getNotes(user, customerId)` (kiểm quyền xem).
4. Route `notes.route.ts`: `GET /api/customers/:id/notes`, `POST /api/customers/:id/notes`; đăng ký vào `customers/index.ts` (chỉ **thêm** một dòng).

## Test cần viết (`src/modules/customers/notes.test.ts`, test tích hợp với DB test)
| Ca | Mong đợi |
|---|---|
| thêm hợp lệ rồi đọc | 201, GET thấy ghi chú đầu danh sách (AC1) |
| rỗng / khoảng trắng | 400, 0 dòng mới (AC2) |
| 2.000 và 2.001 ký tự | 201 / 400 (AC3) |
| user chỉ xem | 403, 0 dòng mới (AC4) |
| khách khác org, GET và POST | 404 (AC5) |
| 60 ghi chú | 50 dòng, giảm dần (AC6) |
| log không chứa body | dùng logger giả, kiểm không có chuỗi (AC7) |

Lệnh kiểm theo phạm vi:
```bash
npx eslint src/modules/customers/notes.*.ts
DATABASE_URL_TEST=<DB test của worktree> npx vitest run src/modules/customers/notes.test.ts
```

## Definition of Done
- [ ] AC1–AC7 đạt, mỗi AC có test
- [ ] Đã thấy đỏ: bỏ dòng `assertCustomerEditable` ⇒ test AC4 đỏ; bỏ `WHERE org_id` ⇒ test AC5 đỏ (ghi lỗi đỏ vào Log)
- [ ] Lint + test theo phạm vi xanh; CI xanh trên PR
- [ ] Chỉ đụng tệp của story; không tệp > 800 dòng
- [ ] Checkpoint + Log cập nhật; DB test tạm đã xoá
- [ ] Commit có `Refs #12`

## Ghi chú kỹ thuật khác
- Không có route sửa/xoá (QĐ1). Không thêm cột `updated_at`.
- Rủi ro: `customers/index.ts` là tệp dùng chung — chỉ thêm dòng đăng ký.

## Checkpoint (Dev cập nhật LIÊN TỤC)
- Bước hiện tại: —
- AC đã xong: —
- Tệp đã đụng: —
- Việc kế tiếp: —
- Rác tạm: —
- Blocked bởi: —

## Story Change Log (chỉ thêm)

## Review Triage Log (chỉ thêm)

## Log thực hiện
- 2026-12-16 SM Draft — tạo story (ví dụ).
