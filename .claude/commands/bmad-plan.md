---
description: Planning BMAD gộp Phân tích → PM → (UX) → Kiến trúc trong một lệnh. Dùng khi người nói "làm chức năng X", "thêm màn hình…" (việc mới nhiều tệp).
argument-hint: "<slug> <ý tưởng>"
---
Chạy gộp Phân tích → PM → (UX nếu có giao diện) → Kiến trúc trong một lệnh, khi không cần dừng duyệt từng bước.
Vẫn **dừng** ở: câu hỏi mở quan trọng, bản vẽ UX chờ duyệt, và architecture chờ duyệt. Không tự cắt story.

Tham số: `$ARGUMENTS`

## Bước 0 — Xác định slug

Theo `bmad-tooling/README.md` mục "Vị trí tệp": tham số → tên nhánh → thư mục dở dang duy nhất → hỏi người.

## Bước 1 — Phân tích

Làm theo `.claude/commands/bmad-brief.md` (Bước 1–2) ⇒ `bmad/<slug>/brief.md`.
Có câu hỏi mở **chặn** (ảnh hưởng lớn tới PRD/kiến trúc) ⇒ dừng, hỏi người trước khi sang PM. Câu không chặn ⇒ dùng đề xuất mặc định, ghi lại, đi tiếp.

## Bước 2 — PM

Làm theo `.claude/commands/bmad-prd.md` (Bước 1–2) ⇒ `bmad/<slug>/prd.md`.

## Bước 2b — UX (chỉ khi có giao diện)

Làm theo `.claude/commands/bmad-ux.md` ⇒ `DESIGN.md` + `EXPERIENCE.md` + bản vẽ hi-fi.
**Dừng chờ người duyệt bản vẽ** trước khi sang Kiến trúc. Không giao diện ⇒ bỏ bước này.

## Bước 3 — Kiến trúc

Làm theo `.claude/commands/bmad-architect.md` (Bước 1–2) ⇒ `bmad/<slug>/architecture.md`.

## Bước 4 — Báo cáo

- Tệp đã tạo: `brief.md`, `prd.md`, (`DESIGN.md`, `EXPERIENCE.md`), `architecture.md`.
- Gom mọi câu hỏi mở còn treo qua các pha, kèm đề xuất.
- Ghi kết luận quan trọng + đường dẫn tệp lên issue của chức năng.
- **Dừng chờ người duyệt** `architecture.md` rồi mới gợi ý `/bmad-stories <slug>`.
