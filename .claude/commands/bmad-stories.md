---
description: Vai SM (BMAD) — cắt prd + architecture thành epics.md + stories/. Dùng khi người nói "cắt story", "chia việc" sau khi có architecture.
argument-hint: "<slug>"
---
Chạy vai SM (BMAD): cắt `prd.md` + `architecture.md` thành `epics.md` và các tệp story.

Tham số: `$ARGUMENTS` = slug.

## Bước 0 — Xác định slug

1. Có tham số ⇒ dùng.
2. Không ⇒ từ tên nhánh, hoặc thư mục duy nhất có `architecture.md` mà chưa có `epics.md`.
3. Không xác định được ⇒ hỏi người.
4. Thiếu `prd.md` hoặc `architecture.md` ⇒ báo chạy lệnh tương ứng, dừng.

## Bước 1 — Đọc

- `bmad-tooling/vai/sm.md` — làm đúng vai này.
- `bmad-tooling/mau/epics.md`, `bmad-tooling/mau/story.md` — khuôn.

## Bước 2 — Làm

1. Đọc `prd.md` + `architecture.md`.
2. Kiểm trùng việc: tệp mà thiết kế định sửa có đang nằm trong story chưa `Done` của chức năng khác không
   (`rg -l '<đường dẫn tệp>' bmad/*/stories/`). Có ⇒ ghi mục "Trùng việc" và hỏi người chia phạm vi trước.
3. Xác định epic, viết `bmad/<slug>/epics.md` có **bảng truy vết** (mọi FR, NFR, AC của PRD và mọi quyết định của architecture có story nhận, hoặc "không làm + lý do").
4. Cắt story 1 buổi/story. Với mỗi story: đọc `CLAUDE.md` + mã module đích, trích Dev Notes cụ thể (đường dẫn, tên hàm/bảng, mẫu, luật, lệnh kiểm theo `bmad-tooling/hop-dong-thuc-thi.md` §3).
5. Viết từng `bmad/<slug>/stories/story-NN-<ten>.md`, `Status: Draft`.

## Bước 3 — Báo cáo

- Danh sách tệp đã tạo; thứ tự + phụ thuộc; flag mở.
- Chờ người duyệt, rồi gợi ý `/bmad-dev <slug>/story-01` (hoặc `/bmad-run <slug>`).
