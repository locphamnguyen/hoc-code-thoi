---
description: Vai Phân tích (BMAD) — ý tưởng thô → bmad/<slug>/brief.md. Dùng khi người nói "có ý tưởng X", "phân tích yêu cầu này".
argument-hint: "<slug> <yêu cầu thô>"
---
Chạy vai Phân tích (BMAD): biến ý tưởng thô thành `brief.md`.

Tham số: `$ARGUMENTS`

## Bước 0 — Xác định slug

1. Từ đầu tiên của `$ARGUMENTS` dạng kebab-case ⇒ slug; phần còn lại là yêu cầu thô.
2. Không có ⇒ lấy tên nhánh (`git branch --show-current`), bỏ tiền tố `feat/`, `fix/`.
3. Vẫn không có ⇒ hỏi người.
4. Tạo `bmad/<slug>/` nếu chưa có.

## Bước 1 — Đọc

- `bmad-tooling/vai/phan-tich.md` — làm đúng vai này.
- `bmad-tooling/mau/brief.md` — khuôn.
- `CLAUDE.md` của dự án.

## Bước 2 — Làm

1. Ghi nhận yêu cầu thô (`$ARGUMENTS` hoặc ngữ cảnh hội thoại).
2. Kiểm đã có ai làm chưa: `git fetch`; `git log origin/main -- <đường dẫn liên quan>`; `gh issue list --search "<từ khoá>"`; `gh pr list --search "<từ khoá>"`. Có ⇒ dừng, hỏi người.
3. Yêu cầu chạm module cụ thể ⇒ đọc mã module đó (trên `origin/main`).
4. Thực chất là sửa nhỏ (1–3 dòng, 1 tệp) ⇒ báo người, dừng, không tạo brief.
5. Viết `bmad/<slug>/brief.md` theo khuôn.

## Bước 3 — Báo cáo

- Tệp đã tạo.
- Câu hỏi mở (gom một lượt, mỗi câu kèm đề xuất) ⇒ hỏi người **trước** khi gợi ý `/bmad-prd <slug>`.
- Ghi tóm tắt + câu hỏi mở lên issue của chức năng nếu có.
