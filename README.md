# hoc-code-thoi

Bộ khung làm phần mềm cùng AI theo quy trình kỹ thuật phần mềm, không "vibe coding".
Dùng cho khoá **"Claude Code qua Orca"** (5 buổi) của anh Lộc. Học xong, bạn chép bộ này vào dự án của mình và dùng tiếp.

## Kho này có gì

- **`CLAUDE.md` mẫu**: luật làm việc mà Claude Code tự đọc mỗi phiên. Bạn điền cho dự án của mình.
- **`bmad-tooling/`**: quy trình BMAD (Breakthrough Method for Agile AI-Driven Development — phát triển linh hoạt có AI dẫn dắt).
  Mỗi pha có một **vai** (role), một **khuôn** tài liệu và **câu lệnh mẫu**.
- **`.claude/commands/`**: 12 lệnh `/bmad-*` để gọi từng vai trong Claude Code.
- **Ví dụ trọn bộ** nhỏ: app "Sổ ghi chú khách hàng", từ ý tưởng tới story có thể code.

## Dành cho ai

- Người đã cài Claude Code (chạy qua Orca hoặc terminal) và có một dự án dùng git + GitHub.
- Người muốn AI viết mã **có kiểm soát**: yêu cầu rõ, thiết kế được duyệt, có test, có người duyệt.
- Không cần biết BMAD trước. Cần biết git cơ bản: nhánh, commit, PR (pull request — yêu cầu gộp mã).

## Luồng BMAD trong một hình

```mermaid
flowchart LR
    I([Issue GitHub]) --> B[brief.md<br/>Phân tích]
    B -->|người duyệt| P[prd.md<br/>PM]
    P -->|có giao diện| U[bản vẽ + DESIGN.md<br/>UX]
    P -->|không giao diện| A
    U -->|người duyệt| A[architecture.md<br/>Kiến trúc]
    A -->|người duyệt| S[epics.md + stories/<br/>SM]
    S --> D[code + test<br/>Dev]
    D --> Q{QA<br/>săn lỗi}
    Q -->|trả lại| D
    Q -->|Done| N{còn story?}
    N -->|còn| D
    N -->|hết| R[retrospective.md<br/>Retro]
    R --> X([PR → merge → đóng issue])
```

Mỗi mũi tên "người duyệt" là một **cổng**: bạn đọc tài liệu, sửa hoặc đồng ý, rồi mới sang pha sau.
AI viết nháp, **người quyết**.

## Dùng trong 5 phút

**1. Lấy bộ khung** (kho private, cần được mời vào `ThienPhucCompany`):

```bash
git clone https://github.com/ThienPhucCompany/hoc-code-thoi.git
```

**2. Chép vào dự án của bạn** (Git Bash; thay đường dẫn cho đúng máy bạn):

```bash
SRC=./hoc-code-thoi
REPO=../du-an-cua-toi

cp -n "$SRC/CLAUDE.md" "$REPO/"                       # -n: không ghi đè tệp đã có
mkdir -p "$REPO/bmad-tooling" "$REPO/.claude/commands"
cp -rn "$SRC/bmad-tooling/." "$REPO/bmad-tooling/"
cp -n "$SRC/.claude/commands/"*.md "$REPO/.claude/commands/"

# Kế hoạch tạm của từng chức năng nằm ở bmad/<slug>/, mặc định không commit
grep -qx '/bmad/' "$REPO/.gitignore" 2>/dev/null || printf '\n/bmad/\n' >> "$REPO/.gitignore"
```

Dự án đã có `CLAUDE.md`? Đừng ghi đè. Mở hai tệp cạnh nhau, chép các mục còn thiếu (quy trình, 3 trụ, bất biến, định nghĩa "xong").

**3. Điền cho dự án**: trong `CLAUDE.md` thay mọi chỗ `<!-- điền: ... -->` (tên dự án, lệnh build/test/lint).
Trong `bmad-tooling/hop-dong-thuc-thi.md` điền các mục ghi "điền theo `CLAUDE.md`". Đừng để AI tự bịa lệnh.

**4. Thử một chức năng.** Tạo issue (vd #12 "Ghi chú nhanh cho khách hàng"), tạo nhánh `feat/ghi-chu-khach-hang`, rồi trong Claude Code:

```
/bmad-brief ghi-chu-khach-hang  Sale cần ghi chú nhanh cho từng khách. Xem issue #12.
```

Đọc `bmad/ghi-chu-khach-hang/brief.md`, trả lời câu hỏi mở, duyệt. Tiếp tục:

```
/bmad-prd ghi-chu-khach-hang
/bmad-ux ghi-chu-khach-hang            ← chỉ khi có giao diện
/bmad-architect ghi-chu-khach-hang
/bmad-stories ghi-chu-khach-hang
/bmad-dev ghi-chu-khach-hang/story-01
/bmad-qa ghi-chu-khach-hang/story-01
/bmad-retro ghi-chu-khach-hang         ← một lần, khi mọi story Done
```

**5. Việc nhỏ** (sửa 1–3 dòng, 1 tệp) thì **bỏ BMAD**, làm thẳng theo `CLAUDE.md`: issue → nhánh → test đỏ → sửa → test xanh → PR.

Không dùng lệnh `/bmad-*`? Dán câu lệnh trong [`bmad-tooling/cau-lenh.md`](bmad-tooling/cau-lenh.md) vào Claude Code cũng được.

## Bản đồ tệp

| Tệp | Dùng để |
|---|---|
| [`CLAUDE.md`](CLAUDE.md) | Mẫu luật dự án. Điền rồi dùng. |
| [`bmad-tooling/README.md`](bmad-tooling/README.md) | **Đọc trước.** Từng pha: ai làm, đầu vào, đầu ra, cổng duyệt, khi nào bỏ pha, dọn dẹp. |
| [`bmad-tooling/hop-dong-thuc-thi.md`](bmad-tooling/hop-dong-thuc-thi.md) | Luật vận hành cho mọi agent viết mã: git, DB test, bí mật, chạy song song. |
| [`bmad-tooling/cau-lenh.md`](bmad-tooling/cau-lenh.md) | Câu lệnh mẫu cho từng pha; chạy song song bằng Orca. |
| [`bmad-tooling/vai/`](bmad-tooling/vai/) | 7 vai: [phân tích](bmad-tooling/vai/phan-tich.md), [PM](bmad-tooling/vai/pm.md), [UX](bmad-tooling/vai/ux.md), [kiến trúc](bmad-tooling/vai/kien-truc.md), [SM](bmad-tooling/vai/sm.md), [Dev](bmad-tooling/vai/dev.md), [QA](bmad-tooling/vai/qa.md). |
| [`bmad-tooling/mau/`](bmad-tooling/mau/) | Khuôn trống: [brief](bmad-tooling/mau/brief.md), [PRD](bmad-tooling/mau/prd.md), [architecture](bmad-tooling/mau/architecture.md), [epics](bmad-tooling/mau/epics.md), [story](bmad-tooling/mau/story.md), [retrospective](bmad-tooling/mau/retrospective.md). |
| [`bmad-tooling/vi-du/`](bmad-tooling/vi-du/so-ghi-chu-khach-hang/) | Ví dụ trọn bộ "Sổ ghi chú khách hàng". |
| [`.claude/commands/`](.claude/commands/) | `/bmad-brief` · `-prd` · `-ux` · `-architect` · `-stories` · `-dev` · `-qa` · `-review` · `-run` · `-retro` · `-plan` · `/save-skill`. |

Sau khi chép, dự án của bạn có dạng:

```
du-an-cua-toi/
  CLAUDE.md                 luật dự án (commit)
  bmad-tooling/             phương pháp BMAD (commit)
  .claude/commands/         lệnh /bmad-* (commit)
  bmad/<slug>/              kế hoạch tạm của một chức năng (không commit)
  bmad/done/<slug>/         chức năng đã xong, giữ để tra cứu
```

## Nguyên tắc chung

- **Issue là nguồn sự thật** của việc. Kết luận quan trọng (quyết định, phạm vi, tiến độ) ghi lên issue, không chỉ nằm trong tệp BMAD.
- **Tài liệu sống trong kho.** Phiên chat có thể mất; tệp trên đĩa thì không. Story có mục Checkpoint để agent khác làm tiếp đúng chỗ.
- **Test đỏ rồi xanh.** Không có bằng chứng (lệnh + kết quả) thì chưa "xong".
- **Người duyệt ở mỗi cổng.** AI không tự chuyển pha khi người chưa đồng ý.

## Nguồn

Khung vai và kỹ thuật (story tự chứa ngữ cảnh, Definition of Done, QA đối kháng, triage, retro) phỏng theo
[BMAD-METHOD](https://github.com/bmad-code-org/bmad-method) (MIT). Nội dung tiếng Việt đúc kết từ quy trình
chạy thật ở dự án ZCRM, đã bỏ chi tiết riêng để ai cũng dùng được.
