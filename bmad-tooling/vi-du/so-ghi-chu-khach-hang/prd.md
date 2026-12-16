# PRD: Sổ ghi chú khách hàng

> VÍ DỤ — không phải chức năng thật.

Issue: #12 · Brief: `brief.md` (đã duyệt; Q1–Q3 đã trả lời)

## Bối cảnh
Ghi chú chăm sóc khách đang nằm rải rác ngoài hệ thống và mất khi đổi sale. Chức năng này cho phép thêm và xem
ghi chú ngay trên màn chi tiết khách, theo đúng quyền xem/sửa khách hiện có.

## Yêu cầu chức năng (FR)
- FR1: Người có quyền sửa khách thêm được một ghi chú chữ thuần, dài 1–2.000 ký tự. *(brief: Mục tiêu 1, Q1)*
- FR2: Người có quyền xem khách thấy danh sách ghi chú của khách đó, mới nhất trước, mỗi ghi chú có tên người viết và thời điểm. *(brief: Mục tiêu 2)*
- FR3: Khối "Ghi chú" nằm cuối tab "Thông tin" của màn chi tiết khách. *(brief: Q3)*

## Yêu cầu phi chức năng (NFR)
- NFR1 — Phân quyền: theo luật phân quyền theo tổ chức và quyền bản ghi của `CLAUDE.md`. Không thêm quyền mới.
- NFR2 — Dữ liệu cá nhân: nội dung ghi chú không xuất hiện trong log.
- NFR3 — An toàn hiển thị: ghi chú hiển thị dạng chữ thuần (không render HTML); xuống dòng được giữ.
- NFR4 — Hiệu năng: danh sách trả tối đa 50 ghi chú mới nhất mỗi lần.
- Hợp đồng API/DB đang có: giữ nguyên (chỉ thêm mới).

## User story cấp cao
- Là sale, tôi muốn ghi chú ngay trên màn khách để người tiếp quản biết khách đã được chăm sóc thế nào.
- Là trưởng nhóm, tôi muốn xem lịch sử ghi chú của khách để đánh giá chất lượng chăm sóc.

## Tiêu chí chấp nhận (AC)
- [ ] AC1 (FR1): Given Lan có quyền sửa khách A · When Lan thêm ghi chú "Hẹn gọi lại thứ Hai" · Then ghi chú xuất hiện đầu danh sách của khách A, tác giả "Lan", thời điểm hiện tại (giờ VN, `dd/mm/yyyy HH:mm`).
- [ ] AC2 (FR1, ca biên): Given ghi chú rỗng hoặc chỉ có khoảng trắng · When lưu · Then bị từ chối với thông báo "Ghi chú không được để trống", không lưu gì.
- [ ] AC3 (FR1, ca biên): Given ghi chú dài 2.001 ký tự · When lưu · Then bị từ chối với thông báo "Ghi chú tối đa 2.000 ký tự".
- [ ] AC4 (FR1, bị chặn): Given Minh chỉ có quyền xem khách A · When Minh thêm ghi chú · Then bị từ chối (403), không lưu gì; giao diện không hiện ô nhập.
- [ ] AC5 (FR2, bị chặn): Given khách B thuộc tổ chức khác · When người tổ chức A yêu cầu ghi chú của khách B · Then nhận 404 như khách không tồn tại.
- [ ] AC6 (FR2): Given khách A có 60 ghi chú · When mở tab "Thông tin" · Then thấy 50 ghi chú mới nhất, mới nhất trước.
- [ ] AC7 (NFR3): Given ghi chú chứa `<b>x</b>` và hai dòng · When hiển thị · Then thấy đúng chữ `<b>x</b>` (không in đậm) và giữ xuống dòng.
- [ ] AC8 (FR2): Given khách A chưa có ghi chú · When mở tab "Thông tin" · Then thấy "Chưa có ghi chú nào".

## Ngoài phạm vi
- Sửa/xoá ghi chú, đính kèm, nhắc @người, tìm kiếm, phân trang quá 50.

## Rủi ro nghiệp vụ
- Sale ghi thông tin nhạy cảm vào ghi chú ⇒ nhắc trong hướng dẫn sử dụng; ngoài phạm vi kỹ thuật bản này.

## Ghi chú về UX
Bỏ pha UX vì khối "Ghi chú" dùng lại component danh sách + ô nhập có sẵn của app, người đã đồng ý ở Q3.
Màn mới hoặc luồng mới thì **không** được bỏ UX.
