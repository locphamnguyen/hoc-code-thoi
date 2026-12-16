# CLAUDE.md — <!-- điền: tên dự án -->

> Claude Code tự đọc tệp này mỗi phiên. Giữ ngắn (≤ ~120 dòng): tệp dài thì AI đọc kém và bỏ sót.
> Chi tiết dài đặt ở tệp khác rồi trỏ tới. Xoá mọi chú thích `<!-- điền: ... -->` sau khi điền.

## Dự án là gì

<!-- điền: 2–3 câu. Sản phẩm làm gì, cho ai, chạy ở đâu. -->
<!-- điền: stack, vd "TypeScript + Express + PostgreSQL; web React" -->

Thư mục chính:
<!-- điền: vd
- `src/modules/<ten>/` — mỗi module một thư mục: route → service → repository
- `src/shared/` — helper dùng chung
- `migrations/` — đổi lược đồ DB
- `tests/` — test tích hợp
-->

## Lệnh chạy

```bash
# điền: lệnh thật của dự án, đừng để AI đoán
<lệnh cài>        # vd npm ci
<lệnh chạy dev>   # vd npm run dev
<lệnh test 1 tệp> # vd npx vitest run src/modules/customers/notes.test.ts
<lệnh test đủ>    # vd npm test   (bộ đủ: để CI chạy nếu máy yếu)
<lệnh lint>       # vd npm run lint
<lệnh build>      # vd npm run build
```

- Máy cá nhân: chạy test **theo phạm vi** (tệp/gói vừa đổi). Bộ đủ để CI chạy trên PR.
- DB test riêng, không trỏ test vào DB thật. <!-- điền: cách dựng DB test, tên biến môi trường, vd DATABASE_URL_TEST -->

## Quy trình làm một việc

1. **Issue trước.** Mọi việc bắt đầu từ một issue GitHub. Issue là nguồn sự thật: làm gì, tới đâu, còn gì.
   Nhận việc ⇒ comment lên issue: hiểu đề thế nào, kế hoạch, "xong khi" (lệnh kiểm + kết quả mong đợi).
2. **Nhánh từ `main`:** `git switch -c feat/<ten-ngan> main` (sửa lỗi: `fix/<ten>`). Không commit thẳng `main`.
3. **Test đỏ → xanh.** Viết test tái hiện lỗi / khoá hành vi mới, chạy thấy **đỏ**, rồi mới sửa mã cho **xanh**.
4. **Commit nhỏ**, mỗi commit một ý, message có `Refs #<số issue>`.
   Chỉ `git add <tệp cụ thể>`, không `git add -A` (dễ cuốn tệp không phải của mình).
5. **PR vào `main`**, mô tả: đã làm gì · bằng chứng (lệnh + kết quả) · chưa làm gì. CI xanh + người duyệt rồi mới merge.
6. **Bàn giao trên issue**: kết quả, PR, việc còn lại (mở issue mới nếu có). Dở dang cũng ghi, để người sau tiếp được.

Việc lớn (chức năng mới, đổi lược đồ DB, nhiều module) ⇒ lập kế hoạch theo BMAD trước khi code:
xem `bmad-tooling/README.md`. Sửa nhỏ (1–3 dòng, 1 tệp) ⇒ làm thẳng theo quy trình trên.

## 3 trụ (bắt buộc)

1. **Test.** Tính năng mới kèm test khoá hành vi. Sửa lỗi kèm test tái hiện (đỏ trên mã cũ, xanh sau sửa).
   Test phải đỏ được: thử phá mã một chút, test không đỏ là test giả.
2. **Module tách bạch.** Một tệp một trách nhiệm; tệp > 800 dòng ⇒ tách.
   Luồng một chiều: **route** (nhận/trả HTTP) → **service** (nghiệp vụ) → **helper/repository** (DB, tiện ích).
   Route không gọi DB trực tiếp; service không biết HTTP.
3. **Giữ hợp đồng khi refactor.** Refactor = đổi cấu trúc, không đổi hành vi: API, sự kiện, cột DB giữ nguyên.
   Đổi hợp đồng là quyết định có chủ đích, ghi trong issue/PRD và cập nhật test.

## Bất biến (sai là đắt — không bao giờ phá)

- **Phân quyền theo tổ chức (org).** Mọi truy vấn dữ liệu lọc theo `org_id` lấy từ phiên đăng nhập,
  không lấy từ body/query của client. Sửa bản ghi ⇒ kiểm người này có quyền với **chính bản ghi đó**.
  <!-- điền: tên hàm kiểm quyền của dự án, vd assertCanEdit(user, record) -->
- **SQL tham số hoá.** Dùng `$1`, `?` hoặc query builder. Không nối chuỗi người dùng nhập vào câu SQL.
- **Không lộ bí mật.** Khoá, token, mật khẩu chỉ nằm trong `.env` (không commit). Ghi trong tài liệu/issue
  chỉ **tên biến + nơi lưu**, không ghi giá trị. Thêm biến mới ⇒ thêm vào `.env.example` với giá trị giả.
- **Không xoá volume DB.** Không `docker compose down -v`, không `DROP`/`TRUNCATE` ngoài DB test của mình.
  Dữ liệu thật: sao lưu trước khi đụng.
- **Không phá việc của người khác** trong cùng thư mục làm việc: không `git stash`, `git checkout -- .`,
  `git reset --hard`, `git clean -f`. Cần xem bản gốc ⇒ `git show HEAD:<tệp>`.
<!-- điền: bất biến riêng của dự án, vd "tiền lưu bằng số nguyên đồng", "ngày giờ theo giờ VN" -->

## Khi không chắc thì hỏi

- Chỉ hỏi người khi chạm: **tiền thật · dữ liệu thật không hồi phục được · mật khẩu/OTP/tài khoản bên thứ ba · quyết định kinh doanh**.
  Hỏi một lần, gom mọi câu, mỗi câu kèm đề xuất mặc định.
- Việc kỹ thuật hồi phục được (cách đặt tên, chọn thư viện nhỏ, cấu trúc test) ⇒ tự quyết, ghi lên issue
  "tự quyết: … vì …".
- Sự thật tra được (mã, lược đồ DB, tài liệu) ⇒ tự tra, đừng hỏi.
- Yêu cầu mơ hồ, nhiều cách hiểu ⇒ liệt kê các cách hiểu, không tự chọn rồi làm như đã chốt.
- Thử cùng một cách 2 lần đều hỏng ⇒ dừng, ghi triệu chứng + giả thuyết lên issue, đổi hướng.
  Sửa cùng một chỗ lần thứ 3 ⇒ dừng vá, tìm gốc rễ.

## Định nghĩa "xong"

Chỉ báo "xong" khi đủ **tất cả**:

- [ ] Mọi tiêu chí chấp nhận (acceptance criteria) của issue/story đạt, mỗi tiêu chí có bằng chứng.
- [ ] Có test mới, đã thấy test **đỏ** khi bỏ phần sửa và **xanh** sau khi sửa.
- [ ] Lint + test theo phạm vi xanh trên máy; CI xanh trên PR.
- [ ] Không vi phạm 3 trụ và bất biến ở trên.
- [ ] PR đã mở, có `Refs #N`, mô tả có bằng chứng (lệnh + kết quả thật, số trước → sau).
- [ ] Issue có comment bàn giao; việc còn lại đã thành issue mới.

"Chắc ổn", "đã test" mà không kèm lệnh + kết quả = **chưa xong**.

## Bài học

<!-- Ghi bẫy đã gặp, mỗi bài 1–2 dòng: triệu chứng · gốc rễ · cách tránh · #issue.
     Chỉ ghi khi bài học lặp lại hoặc tốn nhiều công. Dùng lệnh /save-skill. -->
