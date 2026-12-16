# Architecture: <tên chức năng>

> Khuôn trống. Chép vào `bmad/<slug>/architecture.md`. Cách viết: `bmad-tooling/vai/kien-truc.md`.

Issue: #<số> · PRD: `prd.md` (đã duyệt <ngày>) · Bản vẽ: <link, nếu có giao diện>

## Module bị ảnh hưởng
| Module | Đường dẫn | Thay đổi |
|---|---|---|
|  |  |  |

## Tác động DB
- Bảng / cột / index mới: 
- Migration: cần | không (lý do)
- Dữ liệu cũ: <!-- cần chuyển? giá trị mặc định? -->

## API contract
| Method | Path | Request | Response | Lỗi |
|---|---|---|---|---|
|  |  |  |  |  |

## Phạm vi theo tổ chức & phân quyền
- Truy vấn lọc `org_id` (lấy từ phiên đăng nhập): 
- Ai được đọc / sửa: 
- Kiểm quyền ở đâu: <!-- tệp:hàm của mã thật -->

## Quyết định thiết kế
<!-- Mỗi quyết định có hành động phải có story nhận (SM kiểm). -->
- QĐ1: 

## Rủi ro & đánh đổi
- Rủi ro: <...> · Phương án đã cân nhắc: <...> · Chọn vì: <...>

## Giả định cần kiểm
<!-- "Chỉ có N chỗ dùng X" ⇒ kèm lệnh tìm đã chạy thử. Tìm ra thêm ⇒ spec sai ⇒ Blocked. -->
- `rg -n '<mẫu>' src/` ⇒ <kết quả lúc viết>

## Thứ tự triển khai & cách lùi
1. 
- Cách lùi (rollback): 

## Tham chiếu
- Luật dự án: `CLAUDE.md`
