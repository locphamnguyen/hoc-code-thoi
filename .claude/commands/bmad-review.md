---
description: Review đối kháng 3 góc nhìn bằng subagent ngữ cảnh sạch. Dùng khi cần soi kỹ 1 story / 1 diff nhạy cảm trước khi Done.
argument-hint: "<story-id | changes | đường dẫn>"
---
Review sâu đối kháng: 3 góc nhìn độc lập, mỗi góc một subagent ngữ cảnh sạch; tổng hợp, lọc, để người quyết.

Tham số: `$ARGUMENTS`
- story-id ⇒ diff của story đó (từ Baseline).
- `changes` hoặc rỗng ⇒ diff working tree (`git diff`).
- đường dẫn ⇒ phạm vi đó.

Bổ trợ cho vai QA (`bmad-tooling/vai/qa.md`). Dùng cho diff đụng tiền, phân quyền/tổ chức, migration, transaction.

## Nguyên tắc

- Giả định có lỗi; đánh giá cái đã làm, không tin lời tự khai; 0 lỗi phải giải trình; người lọc nhiễu.
- **Ngữ cảnh sạch = bất cân xứng thông tin:** mỗi subagent chỉ nhận **diff + AC + luật liên quan**, KHÔNG nhận Dev Notes, Log hay lý lẽ của Dev.
- Dùng model mạnh cho cả 3 góc; không hạ bậc để tiết kiệm.

## Bước 0 — Dựng phạm vi

1. Xác định đích. Không rõ ⇒ hỏi người.
2. Lấy diff + AC (từ story; không có story thì tóm 1–2 dòng ý định thay đổi). Diff rỗng ⇒ dừng.
3. Diff > 15 tệp ⇒ chia nhóm ≤ 10 tệp theo tài nguyên (route + service + repository + test + migration của cùng một thứ).
   Bỏ tệp sinh tự động, lockfile, dữ liệu mẫu. Working tree lẫn việc phiên khác ⇒ chỉ giữ tệp của đích, liệt kê tệp đã loại.
4. Với mỗi nhóm, tra các mục luật/bẫy trong `CLAUDE.md` khớp tệp trong nhóm. Chỉ đưa các mục khớp, không dán cả tệp.
5. > 4 nhóm ⇒ báo người danh sách, đề xuất thứ tự (tiền/quyền/migration/transaction trước), hỏi có review hết không.
   Được gọi từ `/bmad-qa` hoặc `/bmad-run` (không có người để hỏi) ⇒ tự làm 4 nhóm ưu tiên cao nhất, ghi nhóm bỏ qua.

## Bước 1 — 3 góc nhìn (3 subagent song song mỗi nhóm; các nhóm chạy lần lượt)

Mỗi phát hiện phải kèm `tệp` + **đoạn mã trích nguyên văn 1–5 dòng**. Số dòng là phụ.

Ràng buộc cho cả 3: chỉ đọc, **không sửa mã**; không chạy bộ test đủ; không `git checkout`/`stash` để xem bản gốc (dùng `git show HEAD:<tệp>`); theo `bmad-tooling/hop-dong-thuc-thi.md`.

- **Góc 1 — Đúng/luật.** Lỗi logic + vi phạm luật: lọc `org_id`, kiểm quyền bản ghi, SQL tham số hoá, bí mật, múi giờ, giới hạn `limit`/`page`, migration, transaction/khoá/chống trùng, test chạm DB thật. Thêm 3 lượt:
  - A — trùng logic: mỗi hàm/hằng mới ⇒ `rg` tìm hàm cùng việc đã có (so logic, không so tên).
  - B — dòng bị xoá: mỗi khối `-` có ý nghĩa ⇒ nó từng giữ bất biến gì, dòng mới nào còn giữ? Không chỉ ra được ⇒ lỗi.
  - C — hunk ↔ AC: hunk không ứng với AC nào ⇒ liệt kê "thay đổi không khai" (để người xét).
- **Góc 2 — Ca biên.** Đi **cơ học** mọi nhánh từ dòng đổi: if/loop/return sớm/lỗi; rỗng/null, off-by-one, tràn số, ép kiểu, race, timeout;
  nhánh ngầm của tập hữu hạn (enum/trạng thái). Phạm vi: diff + thứ diff gọi trực tiếp. Tự soát vòng 2 theo từng loại ca biên.
  Chỉ báo nhánh **chưa có guard**: điều kiện kích hoạt + guard tối thiểu + hệ quả. Không tự gán mức độ.
- **Góc 3 — Hở kiểm chứng.** Một câu hỏi: "hành vi này nếu hỏng ở chỗ nó được dùng, có test nào đỏ không?"
  - Diff thuần không đổi hành vi (format, comment, đổi tên) ⇒ báo sạch, dừng.
  - Loại hở: regression (chỗ dùng hỏng mà không test nào đỏ) · missing-adoption (chỗ khác nên dùng logic mới mà không) · broken-verification (test skip, không chạy, assert yếu) · **mối nối** (test hàm kỹ, chỗ gọi thì không — đổi đối số ở chỗ gọi mà 0 test đỏ).
  - Mỗi phát hiện nêu **phép phá nhỏ nhất** (đảo nhánh, bỏ mặc định, bỏ trường, bỏ lời gọi) mà không test nào bắt.
  - Không tính: test chỉ kiểm không-ném-lỗi, chỉ snapshot, chỉ đếm lời gọi mock. Không báo: cái compiler đã chặn, "coverage thấp" suông.
  - Đọc test thật, tìm cả kho theo tên hàm trước khi nói "không có test".

## Bước 2 — Tổng hợp và lọc

1. Gom phát hiện, bỏ trùng theo tệp + đoạn trích.
2. **Kiểm neo:** `grep -nF '<dòng trích>' <tệp>` để lấy số dòng thật. Không khớp ⇒ mở tệp xem; bịa ⇒ bỏ, ghi vào mục đã loại.
3. Bỏ nhiễu, nitpick, hiểu nhầm. Đánh dấu phát hiện "cần người quyết".
4. Xếp mức: Critical (sai tiền, lộ dữ liệu tổ chức khác, mất dữ liệu) → High → Medium → Low.
   Mỗi phát hiện: tệp:dòng · điều kiện tái hiện · hệ quả · cách sửa.

## Bước 3 — (tuỳ chọn) Lượt 2

Lượt 1 có lỗi thật đáng kể ⇒ chạy lại Góc 1 + Góc 2 cho nhóm nhạy cảm, đưa danh sách lỗi đã biết kèm dặn "đã biết, tìm lỗi KHÁC".
Dừng khi một lượt không thêm lỗi mới.

## Bước 4 — Báo cáo

- Danh sách lỗi đã lọc, xếp hạng, làm được ngay.
- Mục riêng "Phát hiện khác" (vấn đề thật Góc 3 thấy trên đường đi).
- Review story ⇒ gợi ý QA cập nhật Status. Không tự sửa mã.
- 0 lỗi ⇒ giải trình đã đi nhánh nào, đọc test nào, kiểm luật nào.
