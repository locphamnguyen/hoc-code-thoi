---
description: Retrospective cấp epic — săn lỗi xuyên story bằng bằng chứng, ra phán quyết nghiệm thu. Dùng khi mọi story Done, "nhìn lại cả chức năng".
argument-hint: "<slug>"
---
Retrospective cấp **epic** dựa trên bằng chứng: đọc lại toàn bộ dấu vết một chức năng, săn lỗi mà không story lẻ nào thấy, rồi ra phán quyết nghiệm thu.

Tham số: `$ARGUMENTS` = slug. Tìm ở `bmad/<slug>/` rồi `bmad/done/<slug>/`. Không thấy ⇒ hỏi người.

## Vì sao cần

`/bmad-qa` và `/bmad-review` soi **một** story. Chúng không thấy lỗi của **cả epic**: 5 story mỗi story thêm 200 dòng,
không story nào thấy tệp 1.000 dòng chúng cùng dựng lên.

**Luật vàng: không có nguồn thì không phải phát hiện.** Mỗi phát hiện chỉ được tệp:dòng, commit hoặc kết quả lệnh. Không chỉ được ⇒ bỏ.
Ưu tiên số đo bằng lệnh (`git`, `rg`, `wc`) hơn cảm nhận.

## Bước 0 — Dựng phạm vi bằng chứng

1. Đọc `epics.md`, mọi `stories/story-*.md`, `deferred-work.md` (nếu có).
2. Dải diff: `Baseline` của story đầu → `HEAD`. Không có Baseline ⇒ commit đầu tiên chạm đường dẫn của chức năng
   (`git log --oneline --reverse -- <path> | head -1`). Mã chưa commit ⇒ khoanh theo "Tệp đã đụng" của từng story.
3. Nhiều kho ⇒ làm riêng từng kho. **Baseline là hash của một kho**: dùng ở kho khác sẽ ra rỗng mà không báo lỗi.
4. Khoanh theo **đường dẫn**, không theo message commit (commit gộp thì message không phản ánh nội dung).
5. `git cat-file -e <Baseline>` trước. Lỗi (lịch sử bị viết lại) ⇒ dùng đường dẫn, ghi vào "Phạm vi không quét được".
6. Số liệu thô:
   ```bash
   git log --oneline <base>..HEAD -- <path>
   git diff --stat <base>..HEAD -- <path>
   git diff <base>..HEAD --numstat -- <path> | sort -rn | head -15
   ```

## Bước 1 — 5 góc nhìn cấp epic

Mỗi góc: phát hiện kèm nguồn, hoặc "đã kiểm, sạch — kiểm bằng <lệnh>".

1. **Trùng lặp giữa story** — hai story giải cùng bài hai cách; story sau viết lại hàm story trước đã có.
2. **Tệp phình** — xếp theo `--numstat`, rồi **mở tệp xem kích thước, cấu trúc thật** (> 800 dòng là vi phạm trụ 2). Thay đổi nhiều chỉ là ứng viên.
3. **Lệch mẫu** — đặt tên, xử lỗi, cấu trúc test, ranh giới module so với mã xung quanh.
4. **Spec ↔ thực tế** — so `prd.md`/`architecture.md` với thứ đã làm. Mỗi chỗ lệch xếp: **lỗi** (sửa) · **lệch có chủ đích** (ghi lại) · **spec cần cập nhật** (đề xuất, không tự sửa).
   Mỗi `patch` trong Review Triage Log ⇒ lấy một định danh đặc trưng, `git log -S '<định danh>' -- <đường dẫn mã>`. Không ra commit ⇒ bản vá đã mất giữa QA và commit ⇒ lỗi.
5. **Luật `CLAUDE.md` trên toàn diff** — lọc `org_id`, SQL tham số hoá, bí mật, múi giờ, migration đúng quy ước, không lệnh nào trỏ test vào DB thật.
   `rg -n 'MUTATION' <đường dẫn đã đổi>` ⇒ phải 0 (kèm đối chứng lệnh có chạy).

Có subagent ⇒ mỗi góc một subagent ngữ cảnh sạch, trả **bằng chứng + phạm vi đã kiểm**, không trả phán quyết; agent chính tổng hợp.
Không có ⇒ làm góc 4 và 5 trước (giá trị cao nhất), ghi góc nào bị thu hẹp.

## Bước 2 — Đối chiếu nợ

Với mỗi mục chưa xong trong `deferred-work.md`:
- Gọi tên nó (số mục + tóm tắt nguyên văn).
- Đã làm chưa — kèm nguồn. Không thấy ⇒ ghi **"không tìm thấy bằng chứng"** (khác với "chưa kiểm").
- Đã sang issue GitHub chưa. Mục còn mở mà không có trên issue ⇒ nợ sắp rơi: ghi lên issue ngay + ghi phát hiện.
- Không có tệp ⇒ ghi "không có tệp" (khác "có tệp mà rỗng").
- Mỗi câu hỏi mở trong `epics.md`/story phải trỏ tới story, mục nợ, hoặc quyết định đã ghi. Không trỏ đâu ⇒ phát hiện.

## Bước 3 — Định tuyến phát hiện (mỗi phát hiện 2 quyết định)

| Quyết định | Giá trị |
|---|---|
| Xử lý ca này | `fix-now` · `defer` · `accept-as-is` |
| Chặn ca sau | sửa cách viết AC · cắt story khác đi · thêm luật/cổng · không |

Cột 2 biến lỗi lặp thành **thay đổi quy trình**. Phát hiện từ subagent hay từ Log của Dev là báo cáo chưa kiểm: mở nguồn xác minh trước. Lệnh này **đề xuất**, không tự sửa mã/spec/story.

## Bước 4 — Phán quyết

- **Accepted** — AC đạt có bằng chứng, 0 phát hiện chặn, mọi story `Done`.
- **Accepted-with-open-items** — AC đạt, còn phát hiện đã defer và có người theo dõi; vẫn đòi mọi story `Done`.
- **Rejected** — AC không đạt, hoặc còn phát hiện chặn, hoặc **bất kỳ story nào chưa `Done`** (kể cả `Blocked`).

Ba luật cứng: (1) quyết định của người luôn đè phán quyết máy; (2) trượt AC mà người chưa quyết ⇒ ghi **"không nghiệm thu"**, không âm thầm ghi Accepted; (3) story chưa `Done` ⇒ Rejected, không làm nhẹ.

## Bước 5 — Ghi kết quả

Tạo `bmad/<slug>/retrospective.md` theo khuôn `bmad-tooling/mau/retrospective.md`, gồm cả **Ghi chú phát hành** cho người dùng cuối
(Mới · Thay đổi cách dùng · Sửa lỗi; ngôn ngữ nghiệp vụ, không tên bảng/endpoint/story; bỏ thay đổi nội bộ).

Báo người: phán quyết + phát hiện chặn + việc cần người quyết. Nợ mới ⇒ append `deferred-work.md` **và** ghi lên issue — bắt buộc trước khi dời sang `bmad/done/` (`bmad/` không có git, dời đi là chôn nợ).
Bài học quy trình đáng giữ ⇒ gợi ý `/save-skill`.

## Cấm

- Phát hiện không có nguồn.
- Tự sửa mã, spec, story.
- Ghi Accepted khi còn story chưa `Done`.
- Im lặng bỏ qua phạm vi không quét được.
