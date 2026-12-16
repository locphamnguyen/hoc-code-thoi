# Story 02: Khối "Ghi chú" trên màn chi tiết khách

> VÍ DỤ — không phải chức năng thật. Mục Checkpoint và Log đã điền mẫu để bạn thấy một story đang làm dở trông thế nào.

Status: In Progress
Baseline: a1b2c3d (kho web-app)
Review-loop: 0
Followup-review: —
Refs: #12
Phụ thuộc: story-01 (API phải đã merge)

## Bối cảnh
Epic 2. Thêm khối "Ghi chú" cuối tab "Thông tin" của màn chi tiết khách: ô nhập + nút "Lưu" + danh sách ghi chú.
Gọi API của story-01. Dùng lại component sẵn có, không thêm phong cách mới.

## Tiêu chí chấp nhận (AC)
- [ ] AC1: Given Lan có quyền sửa khách A, đang ở tab "Thông tin" · When nhập "Hẹn gọi lại thứ Hai" và bấm "Lưu" · Then ghi chú hiện ở đầu danh sách không cần tải lại trang, ô nhập trống lại.
- [ ] AC2: Given khách A có ghi chú · When mở tab "Thông tin" · Then mỗi ghi chú hiện tên người viết và thời điểm dạng `dd/mm/yyyy HH:mm` theo giờ VN.
- [ ] AC3: Given ghi chú `<b>x</b>` gồm hai dòng · When hiển thị · Then thấy đúng chữ `<b>x</b>` không in đậm, giữ xuống dòng.
- [ ] AC4: Given khách chưa có ghi chú · When mở tab · Then thấy "Chưa có ghi chú nào".
- [ ] AC5: Given Minh chỉ có quyền xem khách A · When mở tab · Then thấy danh sách, **không** thấy ô nhập và nút "Lưu".
- [ ] AC6: Given API trả 400 · When bấm "Lưu" · Then hiện đúng thông báo lỗi từ API dưới ô nhập, nội dung đã gõ không mất.

## Dev Notes (ngữ cảnh trích sẵn)
- Tệp: tạo `src/web/customers/CustomerNotes.tsx` (+ `CustomerNotes.test.tsx`); thêm `<CustomerNotes customerId={id} canEdit={perm.canEdit} />` cuối tab "Thông tin" trong `CustomerDetail.tsx` — **chỉ thêm** một dòng.
- Gọi API qua `apiClient.get/post` trong `src/web/lib/apiClient.ts` (đã gắn token, đã đổi lỗi 4xx thành `ApiError` có `.message`).
- Mẫu danh sách + ô nhập: `src/web/orders/OrderComments.tsx` (cùng hình dạng, đã có state rỗng/đang tải).
- Định dạng giờ: `formatDateTimeVN(iso)` trong `src/web/lib/date.ts`. Không tự viết hàm mới.
- Quyền: `perm.canEdit` đã có trong `CustomerDetail.tsx` (lấy từ API khách).
- Hiển thị chữ thuần: `{note.body}` + CSS `white-space: pre-wrap`. **Cấm** `dangerouslySetInnerHTML` (QĐ2).
- Luật `CLAUDE.md` áp dụng: module tách bạch (component không gọi `fetch` trần) · không lộ dữ liệu khách trong log trình duyệt.

## Việc kỹ thuật theo tầng
1. Giao diện: `CustomerNotes.tsx` — state `notes`, `loading`, `error`, `draft`; tải khi mount; lưu thì POST rồi chèn đầu danh sách.
2. Gắn vào `CustomerDetail.tsx`.

## Test cần viết (`CustomerNotes.test.tsx`, mock `apiClient`)
| Ca | Mong đợi |
|---|---|
| lưu thành công | ghi chú lên đầu, ô nhập trống (AC1) |
| hiển thị giờ VN | `2026-12-16T03:05:00Z` ⇒ `16/12/2026 10:05` (AC2) |
| `<b>x</b>` | không có phần tử `<b>` trong DOM (AC3) |
| danh sách rỗng | "Chưa có ghi chú nào" (AC4) |
| `canEdit=false` | không có ô nhập, nút (AC5) |
| API 400 | hiện thông báo lỗi, `draft` giữ nguyên (AC6) |

Kiểm trên trình duyệt (bắt buộc, story tạo khối giao diện mới): chạy app với API story-01, làm AC1, AC5 bằng hai tài khoản thử.

Lệnh kiểm theo phạm vi:
```bash
npx eslint src/web/customers/CustomerNotes.tsx src/web/customers/CustomerDetail.tsx
npx vitest run src/web/customers/CustomerNotes.test.tsx
```

## Definition of Done
- [ ] AC1–AC6 đạt; AC1, AC5 có bằng chứng trên trình duyệt
- [ ] Đã thấy đỏ: đổi `canEdit` thành luôn `true` ⇒ test AC5 đỏ
- [ ] Lint + test theo phạm vi xanh; CI xanh trên PR
- [ ] Chỉ đụng tệp của story
- [ ] Checkpoint + Log cập nhật; rác đã dọn
- [ ] Commit có `Refs #12`

## Checkpoint (Dev cập nhật LIÊN TỤC)
- Bước hiện tại: viết test AC5–AC6
- AC đã xong: AC1, AC2, AC3, AC4 (test xanh, đã thấy đỏ trước)
- Tệp đã đụng: `src/web/customers/CustomerNotes.tsx`, `src/web/customers/CustomerNotes.test.tsx`
- Việc kế tiếp: thêm prop `canEdit` ẩn ô nhập (AC5) → test AC6 với mock lỗi 400 → gắn vào `CustomerDetail.tsx` → kiểm trên trình duyệt
- Rác tạm: không
- Blocked bởi: —

## Story Change Log (chỉ thêm)

## Review Triage Log (chỉ thêm)

## Log thực hiện
- 2026-12-16 SM Draft — tạo story (ví dụ).
- 2026-12-17 Dev In Progress — Baseline a1b2c3d. AC1–AC4 xong: `npx vitest run src/web/customers/CustomerNotes.test.tsx` ⇒ 4/4 xanh; bỏ `white-space` + đổi sang innerHTML ⇒ test AC3 đỏ, đã khôi phục.
