---
description: Vai Dev (BMAD) — làm 1 story. Dùng khi người nói "làm story-01 đi", "dev story X". Tham số = story-id.
argument-hint: "[<slug>/]story-NN"
---
Chạy vai Dev (BMAD): làm đúng một story.

Tham số: `$ARGUMENTS` = story-id (vd `story-02` hoặc `ghi-chu-khach-hang/story-02`).

## Bước 0 — Tìm story

1. Không có tham số ⇒ hỏi người story nào.
2. Có slug ⇒ tìm `bmad/<slug>/stories/story-NN-*.md`. Không có slug ⇒ tìm trong `bmad/*/stories/`; khớp nhiều tệp ⇒ hỏi người.
3. Không thấy ⇒ báo chạy `/bmad-stories`, dừng.

## Bước 1 — Đọc (bắt buộc)

- `bmad-tooling/vai/dev.md` — làm đúng vai này.
- `bmad-tooling/hop-dong-thuc-thi.md` — luật vận hành (git, DB test, bí mật, song song). Không bỏ kể cả story nhỏ.

## Bước 2 — Làm

1. **Theo trạng thái:** `In Progress` ⇒ làm **tiếp** từ Checkpoint · `Review`/`Done` ⇒ hỏi người · `Blocked` ⇒ báo điều kiện, dừng · `Draft` ⇒ làm từ đầu.
   Story bị QA trả về ⇒ đọc toàn bộ Story Change Log + lượt mới nhất của Review Triage Log, giữ phần KEEP.
2. Đọc story; mở đầy đủ các tệp Dev Notes trỏ tới.
3. Đọc `CLAUDE.md` (3 trụ, bất biến, lệnh kiểm). Có giao diện ⇒ đọc bản vẽ đã duyệt.
4. `Draft` ⇒ đổi `Status: In Progress`, ghi `Baseline: <git rev-parse HEAD>` (nhiều kho ⇒ mỗi kho một dòng có nhãn).
5. Với từng AC: viết test → thấy **đỏ** → viết mã → **xanh** → cập nhật Checkpoint.
6. Kiểm **theo phạm vi** bằng lệnh của dự án (lint + test tệp đã đổi). Bộ đủ để CI nếu `CLAUDE.md` nói vậy.
7. Dọn rác (mục "Rác tạm" trong Checkpoint), ghi `Dọn dẹp:` vào Log. Còn rác ⇒ chưa `Review`.
8. Kiểm xanh ⇒ `Status: Review`, thêm dòng Log thực hiện (ngày, tệp đã đổi, lệnh + kết quả).

Không commit/push nếu người không bảo. Phát hiện architecture sai ⇒ dừng, báo người.

## Bước 3 — Báo cáo

- Đường dẫn story + Status mới.
- Tệp mã đã đổi.
- Lệnh kiểm + kết quả thật (và lỗi đỏ đã thấy trước khi sửa).
- Gợi ý `/bmad-qa <story-id>`.
