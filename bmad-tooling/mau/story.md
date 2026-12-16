# Story NN: <tên ngắn>

> Khuôn trống. Chép vào `bmad/<slug>/stories/story-NN-<ten>.md`. Cách viết: `bmad-tooling/vai/sm.md`.

Status: Draft
Baseline: —        <!-- Dev ghi `git rev-parse HEAD` khi bắt đầu; nhiều kho thì mỗi kho một dòng có nhãn -->
Review-loop: 0     <!-- QA +1 trước mỗi lần trả story_defect; > 3 ⇒ Blocked -->
Followup-review: — <!-- QA ghi khi Done: yes | no -->
Refs: #<số issue>
Phụ thuộc: <!-- story-0X | không -->

## Bối cảnh
<!-- Vì sao có story này, nằm ở đâu trong epic. 2–3 câu. Một việc làm được trong 1 buổi. -->

## Tiêu chí chấp nhận (AC)
<!-- Given/When/Then. Nêu tính chất đo được, không ghim cách làm. -->
- [ ] AC1: Given <...> · When <...> · Then <...>
- [ ] AC2 (bị chặn): Given <...> · When <...> · Then <...>
- [ ] AC3 (ca biên): Given <...> · When <...> · Then <...>

## Dev Notes (ngữ cảnh trích sẵn — Dev không phải tự tra)
- Module / đường dẫn: 
- Mẫu cần theo: <!-- trích ngắn + tệp gốc -->
- Luật `CLAUDE.md` áp dụng: <!-- liệt kê đúng luật liên quan -->
- Đã có, tái dùng: <!-- tên hàm, tệp -->
- Giả định cần kiểm: <!-- lệnh rg + kết quả mong đợi; khác ⇒ Blocked -->

## Việc kỹ thuật theo tầng
1. DB / migration: 
2. Repository: 
3. Service: 
4. Route / API: 
5. Giao diện: 

## Test cần viết
| Ca | Loại | Mong đợi |
|---|---|---|
| <ca vui> | tích hợp | <...> |
| <khác org> | tích hợp | 404 |
| <không quyền> | tích hợp | 403 |
| <ca biên> | đơn vị | <...> |

Lệnh kiểm theo phạm vi:
```bash
<lệnh lint tệp đã đổi>
<lệnh test tệp liên quan>
```

## Definition of Done
- [ ] Mọi AC đạt, mỗi AC có bằng chứng
- [ ] Test mới đã thấy đỏ khi bỏ phần sửa, xanh sau khi sửa
- [ ] Bất biến giữ (org, quyền bản ghi, SQL tham số hoá, bí mật)
- [ ] Lint + test theo phạm vi xanh; CI xanh trên PR
- [ ] Chỉ đụng tệp của story; không tệp > 800 dòng
- [ ] Checkpoint + Log cập nhật; rác đã dọn
- [ ] Commit có `Refs #<số>`

## Ghi chú kỹ thuật khác
- Rủi ro từ architecture: 
- Hợp đồng giữ / đổi: 

## Checkpoint (Dev cập nhật LIÊN TỤC — điểm làm tiếp khi bị ngắt)
- Bước hiện tại: —
- AC đã xong: —
- Tệp đã đụng: —
- Việc kế tiếp: —
- Rác tạm (tệp/DB/worktree tạm đã tạo — dọn trước khi Review): —
- Blocked bởi (chỉ khi Status=Blocked): —

## Story Change Log (chỉ thêm, không sửa — QA ghi khi trả story_defect)
<!-- Mỗi mục: lỗi kích hoạt · đã sửa gì trong story · cách làm sai cần tránh · KEEP: cái đã đúng phải giữ. -->

## Review Triage Log (chỉ thêm, không sửa — QA ghi MỖI lượt, kể cả lượt sạch)
<!-- ### <ngày> — Lượt N (/bmad-qa | /bmad-review)
     - ac_gap / story_defect / patch / defer / reject: 0 hoặc N (high h, medium m, low l)
     - đã xử:
       - [mức][loại] <lỗi + đã xử gì>   (hoặc - none) -->

## Log thực hiện
- <ngày> SM Draft — tạo story.
