# BMAD — quy trình làm một chức năng cùng AI

BMAD (Breakthrough Method for Agile AI-Driven Development) chia việc lớn thành các **pha**.
Mỗi pha có một **vai** (role) do Claude Code đóng, ra một **tệp tài liệu**, và có **người duyệt** trước khi sang pha sau.

Nó hiện thực hoá 4 bước quen thuộc: **Hiểu → Thiết kế → Làm → Kiểm chứng**.
BMAD không thay `CLAUDE.md` của dự án: khi mâu thuẫn, **`CLAUDE.md` thắng**.

## Khi nào dùng, khi nào bỏ

| Mức | Loại việc | Làm thế nào |
|---|---|---|
| 0 | Sửa 1–3 dòng, 1 tệp | **Không BMAD.** Issue → nhánh → test đỏ → sửa → xanh → PR. |
| 1 | Việc nhỏ, 1 module, có mẫu sẵn | Bỏ brief/PRD. Viết thẳng 1 story theo [khuôn](mau/story.md), rồi Dev → QA. |
| 2 | Chức năng vừa, vài module | Đủ planning (`/bmad-plan` hoặc từng lệnh) → stories → Dev/QA → retro. |
| 3 | Chức năng lớn, đổi lược đồ DB, đổi kiến trúc, đụng tiền/quyền | Đủ mọi pha, duyệt từng pha, thêm `/bmad-review` cho diff nhạy cảm. |

Việc đụng **tiền, phân quyền, đăng nhập, dữ liệu khách** luôn ≥ mức 2 dù nhỏ: sai âm thầm là đắt.

## Vị trí tệp

- **`bmad-tooling/`** (thư mục này): phương pháp — vai, khuôn, ví dụ, câu lệnh. Commit vào kho.
- **`bmad/<slug>/`** ở gốc dự án: kế hoạch của **một** chức năng đang làm (brief, prd, architecture, epics, stories…).
  Là tài liệu **tạm**, mặc định **không commit** (`/bmad/` nằm trong `.gitignore`); kết luận quan trọng ghi lên issue.
  Làm một mình và muốn giữ lịch sử? Bỏ dòng `/bmad/` khỏi `.gitignore` — đó là quyết định của nhóm, ghi vào `CLAUDE.md`.
- **`bmad/done/<slug>/`**: chức năng đã xong, giữ để tra cứu. Không "hồi sinh" — việc mới thì tạo slug mới.
- **Slug** (feature-slug): tên ngắn kebab-case của chức năng, vd `ghi-chu-khach-hang`. Lệnh tự xác định theo thứ tự:
  tham số truyền vào → tên nhánh (bỏ `feat/`, `fix/`) → thư mục dở dang duy nhất trong `bmad/` → hỏi người.

## Các pha

| # | Pha | Vai | Lệnh | Đầu vào | Đầu ra | Cổng duyệt của người |
|---|---|---|---|---|---|---|
| 1 | Hiểu vấn đề | [Phân tích](vai/phan-tich.md) | `/bmad-brief` | Ý tưởng thô, issue | `brief.md` | Trả lời hết **câu hỏi mở**; đồng ý phạm vi trong/ngoài. |
| 2 | Đặc tả yêu cầu | [PM](vai/pm.md) | `/bmad-prd` | `brief.md` | `prd.md` | Mỗi yêu cầu (FR) có tiêu chí chấp nhận (AC) kiểm được. |
| 3 | Thiết kế giao diện *(chỉ khi có UI)* | [UX](vai/ux.md) | `/bmad-ux` | `prd.md` | `DESIGN.md`, `EXPERIENCE.md`, bản vẽ hi-fi | **Duyệt bản vẽ.** Chưa duyệt = chưa code giao diện. |
| 4 | Thiết kế kỹ thuật | [Kiến trúc](vai/kien-truc.md) | `/bmad-architect` | `prd.md` (+ bản vẽ) | `architecture.md` | Đồng ý module đụng, đổi DB, API, rủi ro. |
| 5 | Cắt việc | [SM](vai/sm.md) | `/bmad-stories` | `prd.md` + `architecture.md` | `epics.md`, `stories/story-NN-*.md` | Mỗi AC của PRD có story nhận; mỗi story làm được trong 1 buổi. |
| 6 | Làm | [Dev](vai/dev.md) | `/bmad-dev <story>` | 1 story | Mã + test; story `Review` | — (QA kiểm) |
| 7 | Kiểm chứng | [QA](vai/qa.md) | `/bmad-qa <story>` | Story `Review` + diff | Story `Done` hoặc trả về | Người xem kết luận QA; ca `ac_gap` cần người trả lời. |
| 8 | Nghiệm thu cả epic | — | `/bmad-retro <slug>` | Mọi story `Done` | `retrospective.md` | Người đọc phán quyết, quyết định merge/đóng. |

Lệnh gộp và lệnh phụ:

- `/bmad-plan <ý tưởng>` — chạy liền pha 1→4. Dừng ở câu hỏi mở quan trọng và ở bản vẽ UX chờ duyệt. Không tự cắt story.
- `/bmad-review <story|changes>` — săn lỗi sâu bằng 3 góc nhìn độc lập (dùng cho diff nhạy cảm).
- `/bmad-run <slug>` — chạy tuần tự Dev → QA → sửa → QA cho mọi story còn dở, dừng ở 8 điểm cần người, cuối cùng gọi retro.
- `/save-skill` — ghi bài học vào mục «Bài học» của `CLAUDE.md`, có người duyệt trước.

## Vòng đời một story

```
Draft ──/bmad-dev──► In Progress ──xong, kiểm xanh──► Review ──/bmad-qa──► Done
                         ▲                               │
                         └──────── QA trả lỗi ───────────┘
Bất kỳ lúc nào cần người quyết ⇒ Blocked (ghi rõ "Blocked bởi" + câu hỏi)
```

- **Checkpoint**: Dev ghi liên tục trong story (AC đã xong · tệp đã đụng · việc kế tiếp).
  Phiên chết giữa chừng (hết quota, tắt máy) ⇒ phiên mới đọc Checkpoint làm **tiếp**, không làm lại từ đầu.
- **Baseline**: Dev ghi `git rev-parse HEAD` khi bắt đầu, để QA dựng đúng diff.
- QA phân loại mỗi lỗi vào đúng 1 trong 5 loại: `ac_gap` (AC thiếu/mơ hồ — hỏi người) · `story_defect` (story viết thiếu — sửa story, Dev làm lại) ·
  `patch` (sửa ngay) · `defer` (nợ có sẵn — ghi `deferred-work.md`) · `reject` (nhiễu). Trả về quá 3 vòng ⇒ `Blocked`.

## Ba cơ chế giữ chất lượng

1. **QA đối kháng (adversarial).** QA giả định **có lỗi** và đi tìm. Không tin lời Dev tự khai ("đã test") — tự đọc mã, tự chạy test.
   0 lỗi thì phải ghi đã săn những gì.
2. **Story tự chứa ngữ cảnh.** SM trích sẵn đường dẫn, mẫu mã, luật liên quan vào story. Dev không phải tự đi tra — tự tra là nơi AI đoán sai.
3. **Retro cấp epic.** QA chỉ soi từng story. Lỗi của **cả epic** (hai story viết trùng hàm, tệp phình dần, lệch spec) chỉ lộ khi nhìn toàn bộ diff.

## Dọn dẹp khi chức năng xong

Ở đầu `epics.md` luôn có 1 dòng: `> Trạng thái: Planning | In-progress | Blocked(<lý do>) | DONE-removable`.

Khi mọi story `Done` và không còn việc treo:

1. Nợ trong `deferred-work.md` ⇒ chuyển thành issue mới hoặc story mới. Không chuyển đi mà mất nợ.
2. `/bmad-retro <slug>` — bắt buộc. Phán quyết `Rejected` ⇒ chưa được dọn.
3. `/save-skill` — ghi bài học đáng giữ vào `CLAUDE.md`.
4. Kiểm mã đã commit/merge thật: `git log --oneline -- <đường dẫn đã đổi>`.
5. Sao lưu rồi dời: `tar czf /tmp/<slug>.tgz bmad/<slug>` → `mv bmad/<slug> bmad/done/<slug>`. Comment tổng kết lên issue.

**Thư mục chức năng chỉ chứa kế hoạch.** Kiến thức lâu dài (luật, bẫy, hợp đồng API) đặt cạnh mã hoặc trong `CLAUDE.md`/`docs/`, không để trong `bmad/<slug>/`.

## Chạy nhiều agent song song

Mỗi agent **một worktree/workspace riêng + một nhánh + một DB test riêng**. Chia việc theo **tệp sở hữu**, không theo "vùng việc":
hai agent không sửa cùng một tệp. Chi tiết: [`hop-dong-thuc-thi.md`](hop-dong-thuc-thi.md) và [`cau-lenh.md`](cau-lenh.md) (phần Orca).

## Tệp trong thư mục này

- [`hop-dong-thuc-thi.md`](hop-dong-thuc-thi.md) — luật vận hành bắt buộc cho Dev/QA (đọc trước khi chạm mã)
- [`cau-lenh.md`](cau-lenh.md) — câu lệnh mẫu từng pha + cách dùng với Orca
- [`vai/`](vai/) — 7 vai
- [`mau/`](mau/) — khuôn trống
- [`vi-du/so-ghi-chu-khach-hang/`](vi-du/so-ghi-chu-khach-hang/) — ví dụ trọn bộ

Nguồn: phỏng theo [BMAD-METHOD](https://github.com/bmad-code-org/bmad-method) (MIT), đúc kết từ quy trình thật ở dự án ZCRM.
