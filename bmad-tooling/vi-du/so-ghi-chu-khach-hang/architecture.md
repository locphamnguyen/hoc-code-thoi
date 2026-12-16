# Architecture: Sổ ghi chú khách hàng

> VÍ DỤ — không phải chức năng thật.

Issue: #12 · PRD: `prd.md` (đã duyệt)

## Module bị ảnh hưởng
| Module | Đường dẫn | Thay đổi |
|---|---|---|
| customers (backend) | `src/modules/customers/notes.repository.ts` | Mới: đọc/ghi bảng `customer_notes` |
|  | `src/modules/customers/notes.service.ts` | Mới: kiểm quyền, kiểm độ dài, gọi repository |
|  | `src/modules/customers/notes.route.ts` | Mới: 2 endpoint, đăng ký vào router `customers` |
| DB | `migrations/<số kế tiếp>_customer_notes.sql` | Mới: bảng `customer_notes` |
| web | `src/web/customers/CustomerNotes.tsx` | Mới: khối "Ghi chú" |
|  | `src/web/customers/CustomerDetail.tsx` | Thêm `<CustomerNotes>` cuối tab "Thông tin" |

## Tác động DB
- Bảng mới `customer_notes`: `id` (uuid), `org_id`, `customer_id` (FK `customers`), `author_id` (FK `users`), `body` (text), `created_at` (timestamptz, mặc định now()).
- Index `(org_id, customer_id, created_at DESC)` cho truy vấn danh sách.
- Ràng buộc `CHECK (char_length(body) BETWEEN 1 AND 2000)` — lưới cuối, service vẫn kiểm trước.
- Migration: cần (bảng mới). Không dữ liệu cũ.

## API contract
| Method | Path | Request | Response | Lỗi |
|---|---|---|---|---|
| GET | `/api/customers/:id/notes` | — | `200 { items: [{ id, body, authorName, createdAt }] }` tối đa 50, mới nhất trước | 404 không thấy / khác org |
| POST | `/api/customers/:id/notes` | `{ body: string }` | `201 { id, body, authorName, createdAt }` | 400 rỗng/quá dài · 403 không quyền sửa · 404 |

`createdAt` trả ISO 8601 UTC; web đổi sang giờ VN khi hiển thị.

## Phạm vi theo tổ chức & phân quyền
- `org_id`, `author_id` lấy từ phiên đăng nhập (`req.user`), **không** nhận từ body.
- GET: `assertCustomerVisible(user, customerId)` trước khi đọc. POST: `assertCustomerEditable(user, customerId)`.
  Cả hai đã có ở `src/modules/customers/customer.access.ts`; khách khác org ⇒ hàm này ném NotFound (404).
- Repository luôn có `WHERE org_id = $1` dù đã kiểm quyền (phòng thủ hai lớp).

## Quyết định thiết kế
- QĐ1: Ghi chú **không sửa/xoá** được ở bản này ⇒ không cần cột `updated_at`.
- QĐ2: Web render bằng chữ thuần (`{note.body}` trong JSX, CSS `white-space: pre-wrap`), **không** dùng `dangerouslySetInnerHTML`.
- QĐ3: Không log `body`; log chỉ ghi `noteId`, `customerId`.

## Rủi ro & đánh đổi
- Bảng riêng hay cột `notes` trên `customers`? Chọn **bảng riêng**: cần nhiều ghi chú, có tác giả, thời điểm. Cột đơn chỉ giữ một giá trị.
- Phân trang thật hay cắt 50? Chọn **cắt 50** (PRD NFR4) cho đơn giản; phân trang để bản sau.

## Giả định cần kiểm
- "Chỉ có `assertCustomerVisible/Editable` kiểm quyền khách": `rg -n 'assertCustomer' src/modules/` ⇒ chỉ thấy trong `customer.access.ts` và nơi gọi. Thấy hàm kiểm quyền khác ⇒ Blocked, hỏi lại.

## Thứ tự triển khai & cách lùi
1. Migration + repository + service + route + test tích hợp (story-01).
2. Khối web (story-02).
- Cách lùi: gỡ route và component; bảng mới không ai khác dùng, để lại vô hại hoặc thêm migration xoá.

## Tham chiếu
- Luật dự án: `CLAUDE.md` (3 trụ, bất biến phân quyền, SQL tham số hoá)
