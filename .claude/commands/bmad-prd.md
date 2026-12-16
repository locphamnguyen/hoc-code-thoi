---
description: Vai PM (BMAD) — brief.md → prd.md. Dùng khi người nói "viết PRD", "đặc tả yêu cầu" sau khi đã có brief.
argument-hint: "<slug>"
---
Chạy vai PM (BMAD): từ `brief.md` viết `prd.md`.

Tham số: `$ARGUMENTS` = slug.

## Bước 0 — Xác định slug

1. Có tham số ⇒ dùng.
2. Không ⇒ từ tên nhánh, hoặc thư mục `bmad/<slug>/` duy nhất có `brief.md` mà chưa có `prd.md`.
3. Nhiều thư mục dở dang / không xác định được ⇒ hỏi người.
4. Không có `bmad/<slug>/brief.md` ⇒ báo chạy `/bmad-brief` trước, dừng.

## Bước 1 — Đọc

- `bmad-tooling/vai/pm.md` — làm đúng vai này.
- `bmad-tooling/mau/prd.md` — khuôn.

## Bước 2 — Làm

1. Đọc `bmad/<slug>/brief.md`.
2. Còn câu hỏi mở chưa trả lời ⇒ hỏi người trước, không tự giả định.
3. Đọc `CLAUDE.md` + mã/tài liệu module liên quan. Chạm tiền, thanh toán, dữ liệu cá nhân ⇒ đọc kỹ luật tương ứng.
4. Viết `bmad/<slug>/prd.md`: mỗi FR truy về brief; AC dạng Given/When/Then, có đường bị chặn và ca biên.

## Bước 3 — Báo cáo

- Tệp đã tạo.
- Chờ người duyệt. Có giao diện ⇒ gợi ý `/bmad-ux <slug>`; không ⇒ `/bmad-architect <slug>`.
