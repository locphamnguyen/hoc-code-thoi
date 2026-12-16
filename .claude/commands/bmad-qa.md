---
description: Vai QA (BMAD) — review đối kháng 1 story ở Status Review. Dùng khi người nói "QA story-01", "review story X". Tham số = story-id.
argument-hint: "[<slug>/]story-NN"
---
Chạy vai QA (BMAD): review story đã làm, săn lỗi, quyết định `Done` hay trả về.

Tham số: `$ARGUMENTS` = story-id.

## Bước 0 — Tìm story

1. Không có tham số ⇒ hỏi người.
2. Tìm như `/bmad-dev`.
3. Story chưa ở `Review` ⇒ hỏi người có muốn review sớm không; mặc định dừng.

## Bước 1 — Đọc (bắt buộc)

- `bmad-tooling/vai/qa.md` — làm đúng vai này (nguyên tắc đối kháng, 3 góc nhìn, triage).
- `bmad-tooling/hop-dong-thuc-thi.md` — QA tự chạy test nên dễ đụng người khác nhất.
- `CLAUDE.md` — checklist độc lập, kể cả luật story không nhắc.

## Bước 2 — Làm

1. Đọc story: mô tả, AC, Checkpoint, Dev Notes.
2. Dựng diff: `git diff <Baseline>` (gồm cả tệp chưa track), khoanh theo "Tệp đã đụng".
3. Săn theo 3 góc nhìn (đúng/luật · ca biên · hở kiểm chứng). Phá thử mã để xem test có đỏ không; khôi phục và kiểm `git diff` sạch.
   Diff nhạy cảm (tiền, quyền, migration, transaction) ⇒ chạy thêm `/bmad-review <story-id>`.
4. Đối chiếu từng AC: pass/fail kèm bằng chứng.
5. Tự chạy lại lint + test theo phạm vi; bộ đủ tin kết quả CI (nếu đã có PR: `gh pr checks <số>`).
6. Phân loại lỗi: `ac_gap` / `story_defect` / `patch` / `defer` / `reject`, gán mức độ.
7. Append một mục vào `## Review Triage Log` (kể cả lượt sạch). Trích nguyên văn mục vừa ghi trong báo cáo.
8. QA nên chạy ở phiên/subagent khác Dev, dùng model mạnh; khai rõ model đã dùng.

## Bước 3 — Kết luận

- Mọi AC đạt + không vi phạm luật ⇒ `Status: Done`, tick AC, dọn Checkpoint, đặt `Followup-review`.
- Có lỗi ⇒ `In Progress` (hoặc `Blocked` nếu `ac_gap` / `Review-loop` > 3), ghi lỗi actionable vào Log thực hiện.
- Không tự sửa mã, trừ khi người yêu cầu rõ.

## Bước 4 — Báo cáo

- Story + Status mới. Bảng AC pass/fail.
- Lỗi theo loại và mức độ; nếu 0 lỗi: đã săn những gì.
- Dòng cuối: `Dọn dẹp: <đã xoá/khôi phục gì> | giữ lại: <đường dẫn — lý do>`.
