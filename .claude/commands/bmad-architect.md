---
description: Vai Kiến trúc (BMAD) — prd.md → architecture.md. Dùng khi người nói "thiết kế kỹ thuật", "viết architecture" sau khi đã có PRD.
argument-hint: "<slug>"
---
Chạy vai Kiến trúc (BMAD): từ `prd.md` (và bản vẽ đã duyệt) viết `architecture.md`.

Tham số: `$ARGUMENTS` = slug.

## Bước 0 — Xác định slug

1. Có tham số ⇒ dùng.
2. Không ⇒ từ tên nhánh, hoặc thư mục `bmad/<slug>/` duy nhất có `prd.md` mà chưa có `architecture.md`.
3. Không xác định được ⇒ hỏi người.
4. Không có `prd.md` ⇒ báo chạy `/bmad-prd`, dừng.
5. PRD có giao diện mà chưa có bản vẽ được duyệt ⇒ báo chạy `/bmad-ux` trước, dừng.

## Bước 1 — Đọc (bắt buộc, không bỏ)

- `bmad-tooling/vai/kien-truc.md` — làm đúng vai này.
- `bmad-tooling/mau/architecture.md` — khuôn.
- `CLAUDE.md` của **mọi** kho PRD chạm tới.
- Mã thật của module bị ảnh hưởng; module gần giống để tái dùng.
- Có giao diện ⇒ `DESIGN.md`, `EXPERIENCE.md`, bản vẽ đã duyệt.

## Bước 2 — Làm

1. Đọc `prd.md`.
2. Tìm mẫu sẵn có để tái dùng trước khi đề xuất mới.
3. Mọi câu "chỉ có N chỗ…" ⇒ chạy lệnh tìm thật, ghi lệnh + kết quả vào mục "Giả định cần kiểm".
4. Viết `bmad/<slug>/architecture.md`. Không chép luật `CLAUDE.md`, chỉ trỏ tới. Không viết mã.

## Bước 3 — Báo cáo

- Tệp đã tạo; các quyết định chính; câu cần người quyết.
- **Chờ người duyệt** trước khi gợi ý `/bmad-stories <slug>`.
