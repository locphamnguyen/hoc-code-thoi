# Hợp đồng thực thi — luật vận hành cho mọi agent viết mã

Áp dụng cho Dev, QA, reviewer và cả agent chính khi tự làm. Mục đích: **không đụng nhau** và **không làm hỏng máy, dữ liệu dùng chung**.
Hai agent giành cùng một tệp, một DB, một cổng mạng thì cả hai cùng hỏng.

`/bmad-dev`, `/bmad-qa`, `/bmad-run` bắt buộc đọc tệp này trước khi chạm mã.
Mục ghi **«điền theo `CLAUDE.md`»** là chỗ bạn điền cho dự án. `CLAUDE.md` của dự án thắng khi mâu thuẫn. Không chắc lệnh ⇒ đọc `CLAUDE.md`, đừng đoán.

## 0. Nguồn sự thật về việc

- Hàng đợi việc = **issue GitHub**. Tệp BMAD chỉ là kế hoạch của một chức năng; quyết định, mốc tiến độ, kết luận ghi lên issue.
- Nhận việc ⇒ comment lên issue **trước khi sửa**: ai/máy nào, hiểu đề thế nào, sẽ đụng tệp nào, "xong khi" nào.
- Xong hoặc dừng giữa chừng ⇒ comment bàn giao: đã làm gì, bằng chứng, còn gì, người sau bắt đầu từ đâu.
- Chỉ hỏi người khi chạm: mật khẩu/OTP/đăng nhập · tiền thật hoặc dữ liệu thật không hồi phục · quyết định kinh doanh. Còn lại tự quyết, ghi "tự quyết: … vì …".

## 1. Máy và tài nguyên

- Máy cá nhân: test **theo phạm vi** (tệp/gói vừa đổi, 1–2 spec). Bộ đủ và test nặng (E2E, mutation hàng loạt) để **CI** chạy trên PR.
  Lý do: nhiều agent cùng chạy bộ đủ trên một máy là cạn RAM, chết cả loạt.
- Lệnh dài (build, chờ CI > 2 phút) chạy **nền**, làm việc khác rồi quay lại kiểm.
- Việc dài ⇒ **git worktree riêng** (hoặc workspace Orca riêng) cho mỗi việc.
- **DB test riêng cho mỗi worktree.** Không trỏ test vào DB thật hay DB dev dùng chung. Không dùng chung một DB test giữa hai phiên.
  Điền theo `CLAUDE.md`: <!-- cách dựng DB test, vd container Postgres cổng riêng + `createdb <ten>_<so>`; biến DATABASE_URL_TEST -->

## 2. Bí mật

- Không đọc `.env` của người khác hay của môi trường thật. Không in biến môi trường (`env`, `printenv`).
- Không đưa khoá/mật khẩu lên dòng lệnh, vào commit, tài liệu, issue. Chỉ ghi **tên biến + nơi lưu**.
- Thêm biến mới ⇒ thêm vào `.env.example` với giá trị giả.
- Chạy thử chỉ dùng khoá **test**, không dùng khoá thật.
- Lỡ lộ bí mật ⇒ báo người đổi khoá ngay. Đừng chỉ xoá commit.

## 3. Build và test theo phạm vi

Điền theo `CLAUDE.md`. Ví dụ:

```bash
# Node/TypeScript
npx eslint <tệp đã đổi>
npx vitest run <tệp test liên quan>
# Go
gofmt -l <tệp đã đổi>      # phải rỗng
go vet ./<gói đã đổi>/... && go test -count=1 ./<gói đã đổi>/...
# Python
ruff check <tệp> && pytest <tệp test>
```

- Test cần DB mà không có DB thì nhiều framework **bỏ qua** và vẫn báo xanh. Đọc số test đã chạy, đừng tin chữ "ok".
- "Test đỏ có sẵn, không phải do tôi" ⇒ chứng minh: chạy cùng test trên bản `main` sạch (worktree khác) cũng đỏ.
- "Flaky" (lúc đỏ lúc xanh) thường do: làm tròn thời gian, múi giờ (giờ VN ≠ UTC), ranh giới ngày/tháng, thứ tự không cố định. Tìm gốc, đừng chạy lại cho tới khi xanh.

## 4. Git — vùng cấm

- **Cấm** `git checkout -- <tệp>`, `git restore`, `git stash`, `git reset --hard`, `git clean -f` trong thư mục có thể có việc chưa commit của phiên khác.
  Cần xem bản gốc ⇒ `git show HEAD:<tệp> > /tmp/<tệp>`.
- **Commit chỉ tệp của mình:** `git add <từng tệp>` (không `-A`, không `.`), kiểm `git diff --cached --stat` rồi mới commit.
- Message commit có `Refs #<số issue>`.
- Lỡ hỏng tệp chung ⇒ sửa ngược đúng phần mình gây ra, nói thẳng trong báo cáo.
- Executor (Dev/QA chạy dưới agent chính) **không commit/push** nếu lời giao việc không bảo.
- Thư mục không có trong git (`bmad/`) ⇒ trước khi xoá/dời: `tar czf` ra thư mục tạm và kiểm `tar -tzf`.

## 5. Tệp dùng chung và chạy song song

- Tệp dùng chung (router, cấu hình, lược đồ DB, i18n, registry): trước khi sửa, kiểm ai đang giữ
  (`rg -l '<tệp>' bmad/*/stories/` lọc story chưa `Done`; issue đang mở). Có người giữ ⇒ chọn việc khác.
- Sửa tệp dùng chung theo kiểu **thêm vào** (thêm dòng đăng ký), không sửa lại logic người khác.
- **Không hai agent cùng một tệp / một DB / một cổng.** Lệch ⇒ `Blocked`, hỏi người chia lại phạm vi.
- Build đỏ tạm thời khi agent khác đang ghi dở là bình thường: kiểm lại rồi mới kết luận.
- Tệp tạm đặt trong thư mục tạm của phiên hoặc `testdata/` cạnh test. Test không đọc tệp ngoài kho.

## 6. Cơ sở dữ liệu

Điền theo `CLAUDE.md`: <!-- công cụ migration, nơi đặt migration, cách sinh mã từ lược đồ -->

- Đổi lược đồ = **migration mới**. Không sửa migration đã chạy ở môi trường khác.
- Số/tên migration không trùng: kiểm migration mới nhất trên `main` và các PR đang mở trước khi đặt.
- Không `DROP`/`TRUNCATE` ngoài DB test của mình. Không `docker compose down -v`.
- Dữ liệu thật: không đụng nếu chưa sao lưu và issue chưa ghi rõ.

## 7. Trước khi báo Review / Done

- Nêu **lệnh + kết quả thật** (test x/x xanh, lint 0 lỗi, HTTP 200, số trước → sau). Không viết "chắc ổn".
- Mỗi AC có bằng chứng. Story đổi hành vi ⇒ có test **đỏ nếu bỏ phần sửa** (mutant tối thiểu: cố ý phá → thấy đỏ → khôi phục).
- Dọn rác của mình: tệp tạm, DB test tạm, container, worktree, đoạn phá thử (`rg -n 'MUTATION' <đường dẫn đã đổi>` phải 0).
  Ghi dòng `Dọn dẹp:` vào Log của story.
- Đỏ ở phần không thuộc tệp mình sửa = có thể là việc dở của phiên khác ⇒ để nguyên, ghi rõ.

## 8. Cổng kiểm tự động (gate)

- Cổng là kiểm tra máy chạy: lint, test, script `check-*`, workflow CI. Đừng tắt hay sửa cổng cho xanh.
- Không `git commit --no-verify`. Hook lỗi ⇒ sửa nguyên nhân.
- **Cổng mới phải kèm mutant:** cố ý phá thứ cổng canh → thấy đỏ → khôi phục. Cổng chưa từng đỏ là cổng chưa biết có chạy không.
- Điền theo `CLAUDE.md`: <!-- danh sách cổng, workflow CI nào chạy khi nào -->

## 9. Khi bí

- Hai lần thử cùng một cách đều hỏng ⇒ dừng, ghi triệu chứng + giả thuyết vào Checkpoint/issue, đổi hướng hoặc `Blocked`.
- Sửa cùng một chỗ lần thứ 3 ⇒ dừng vá, tìm gốc rễ. Sửa ở **nơi sinh ra lỗi**, không ở nơi lỗi lộ ra.
- Cần người (đăng nhập, tiền thật, việc khó đảo ngược) ⇒ `Blocked`, ghi câu hỏi một chỗ trên issue, chuyển việc khác.
- Chỉ có cách vá tạm ⇒ nói rõ **trước** khi làm, và vẫn tìm gốc rễ.
