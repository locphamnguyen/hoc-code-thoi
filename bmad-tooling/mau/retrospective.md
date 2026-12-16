# Retrospective — <slug>

> Khuôn trống. `/bmad-retro` tạo tệp này ở `bmad/<slug>/retrospective.md`.
> Luật vàng: **không có nguồn thì không phải phát hiện.** Mỗi dòng trỏ được tệp:dòng, commit hoặc kết quả lệnh.

Ngày: <ngày> · Dải diff: <baseline>..<HEAD> · Kho đã quét: <...> · Issue: #<số>

## Phán quyết: Accepted | Accepted-with-open-items | Rejected | Không nghiệm thu
<!-- Còn story chưa Done ⇒ Rejected. Trượt AC mà người chưa quyết ⇒ "Không nghiệm thu". -->

## Số liệu thô
```
git log --oneline <base>..HEAD -- <path>        ⇒ <n> commit
git diff --stat <base>..HEAD -- <path>          ⇒ <n> tệp, +<a> −<d>
```

## 5 góc nhìn cấp epic
<!-- Mỗi góc: phát hiện kèm nguồn, HOẶC "đã kiểm, sạch — kiểm bằng <lệnh>". -->
1. Trùng lặp giữa các story: 
2. Tệp phình qua cả epic: 
3. Lệch mẫu so với mã xung quanh: 
4. Spec ↔ thực tế (lỗi / lệch có chủ đích / spec cần cập nhật): 
5. Luật `CLAUDE.md` trên toàn diff (+ `rg -n 'MUTATION'` = 0): 

## Nợ
<!-- Từng mục deferred-work.md: đã làm (nguồn) / không tìm thấy bằng chứng / đã sang issue #. -->

## Phát hiện + định tuyến
| Phát hiện | Xử lý ca này (fix-now / defer / accept-as-is) | Chặn ca sau (sửa AC / cắt story khác / thêm luật-cổng / không) |
|---|---|---|

## Phạm vi KHÔNG quét được
- 

## Ghi chú phát hành (cho người dùng cuối)
- **Mới:** 
- **Thay đổi cách dùng:** 
- **Sửa lỗi:** 
<!-- Ngôn ngữ nghiệp vụ (tên màn, nút). Không tên bảng, endpoint, story. Không có gì ⇒ "Không có". -->
