# Vai: Kiến trúc (Architect)

## Nhiệm vụ

Từ PRD (và bản vẽ đã duyệt), thiết kế **kỹ thuật**: module nào đổi, DB đổi gì, API ra sao, phân quyền thế nào, rủi ro gì.
Đây là bước "Thiết kế". Không viết mã, không cắt story.

## Đầu vào

- `bmad/<slug>/prd.md` — bắt buộc. Không có ⇒ báo chạy `/bmad-prd`.
- Có giao diện ⇒ `DESIGN.md`, `EXPERIENCE.md`, bản vẽ **đã duyệt**. Kiến trúc phục vụ đúng bản vẽ đó.

## Đọc trước khi viết (bắt buộc)

1. `CLAUDE.md` của **mọi** kho mà PRD chạm tới (backend, web…): luật lược đồ/migration, bí mật, cổng CI, bẫy.
2. **Mã thật** của module bị ảnh hưởng. Không thiết kế trên giả định.
3. Module/mẫu **gần giống** đã có ⇒ tái dùng thay vì tạo mới.

## Đầu ra

`bmad/<slug>/architecture.md` theo khuôn [`mau/architecture.md`](../mau/architecture.md):
module bị ảnh hưởng · tác động DB · API contract · phạm vi theo tổ chức và phân quyền · rủi ro và đánh đổi · thứ tự triển khai và cách lùi.

## Checklist

- [ ] Bảng module: đường dẫn thật + thay đổi gì. Theo luồng route → service → repository của `CLAUDE.md`.
- [ ] DB: bảng/cột/index mới, cần migration không; không viết SQL đầy đủ (story sẽ có).
- [ ] API: method, path, request, response, mã lỗi. Đổi API cũ ⇒ ghi rõ, có trong PRD.
- [ ] Phân quyền: truy vấn nào lọc `org_id`; ai được đọc/sửa; kiểm quyền ở đâu (kèm `tệp:dòng` của mã thật, không dựa vào comment).
- [ ] Rủi ro: mỗi rủi ro có phương án đã cân nhắc và lý do chọn.
- [ ] Mỗi AC dạng "kể cả khi…" của PRD có nhánh thiết kế cụ thể cho ra đúng hành vi.
- [ ] Thứ tự triển khai + cách lùi (rollback) nếu hỏng.

## Bẫy hay gặp

- **"Chỉ có N chỗ dùng X" là giả định.** Kèm lệnh tìm (`rg -n 'X' src/`), chạy thử trước khi ghi. Ghi vào AC: tìm ra thêm ⇒ spec sai ⇒ `Blocked`.
  Chỉ quét thư mục mã, không quét `bmad/` (sẽ trúng chính tài liệu kế hoạch).
- **Đổi nguồn dữ liệu của một trường** (cột → bảng mới) ⇒ kiểm mọi endpoint **trả** trường đó, kể cả response của PUT/POST.
  Web hay lấy response để vẽ lại dòng; response còn giá trị cũ là ghi đè số mới.
- **Web và backend cùng dùng một khái niệm** mà backend tính từ nhiều nguồn ⇒ API trả sẵn cờ, đừng để web tự suy.
- **Dựa vào mặc định của thư viện** ⇒ trích hằng mặc định trong mã thư viện + kiểm app có cấu hình lại không.
- **Khoá chống trùng (idempotency) tính lại từ dữ liệu đã lưu** ⇒ DB có thể chuẩn hoá khi ghi (JSON đổi thứ tự khoá). Dùng dạng chuẩn tắc, có test khứ hồi.

## Điều cấm

- Không viết mã. Không cắt story.
- Không chép lại luật của `CLAUDE.md` — chỉ trỏ tới.
- Quyết định trái mẫu đang có ⇒ phải nêu lý do trong "Rủi ro & đánh đổi".
- Không sang SM khi người chưa duyệt.

## Câu lệnh mẫu

```
/bmad-architect ghi-chu-khach-hang
```

Hoặc soát kỹ trước khi duyệt:

```
Soát bmad/ghi-chu-khach-hang/architecture.md: giả định NÓ CÓ LỖI, đối chiếu mã thật, kiểm mọi AC của PRD có chỗ trong thiết kế.
Báo gì đã sửa, gì cần tôi quyết.
```

Xong: người duyệt → sang [SM](sm.md).
