# Brief: Sổ ghi chú khách hàng

> VÍ DỤ — không phải chức năng thật.

Issue: #12
> Trạng thái: Planning

## Vấn đề
Sale ghi chú về khách (hẹn gọi lại, sở thích, khiếu nại) vào sổ tay hoặc tin nhắn riêng.
Khi khách chuyển sang sale khác, các ghi chú này mất. Quản lý không biết khách đã được chăm sóc tới đâu.

## Mục tiêu
- Sale thêm được ghi chú cho một khách trong ≤ 3 thao tác, ngay trên màn chi tiết khách.
- Ai xem được khách thì xem được toàn bộ ghi chú của khách đó, mới nhất trước, có tên người viết và thời điểm.

## Phạm vi
### Trong phạm vi
- Thêm ghi chú (chữ thuần) cho một khách.
- Xem danh sách ghi chú của một khách.
### Ngoài phạm vi
- Sửa, xoá ghi chú (để bản sau; xem Q2).
- Đính kèm tệp, nhắc @người khác, thông báo thời gian thực.
- Tìm kiếm toàn văn trong ghi chú.

## Đối tượng ảnh hưởng
- Quy trình nghiệp vụ: chăm sóc khách, bàn giao khách giữa sale.
- Vai người dùng & quyền: sale, trưởng nhóm, quản trị — theo quyền xem/sửa khách đang có.
- Báo cáo: không.
- Nhật ký thay đổi: ghi chú tự nó là nhật ký (không sửa được).
- Dữ liệu cũ: không có dữ liệu cần chuyển.

## Bất biến / rủi ro có thể bị đụng
- **Phân quyền theo tổ chức:** ghi chú của khách tổ chức A không được lộ sang tổ chức B.
- **Quyền với bản ghi:** chỉ người được xem khách mới xem được ghi chú; chỉ người được sửa khách mới thêm được.
- **Dữ liệu cá nhân:** ghi chú có thể chứa thông tin khách — không ghi nội dung ghi chú vào log.
- **Hiển thị nội dung người dùng nhập:** nguy cơ XSS nếu render HTML.

## Hiện trạng đã tra
- Màn chi tiết khách: `src/web/customers/CustomerDetail.tsx` — đã có tab "Thông tin", "Đơn hàng".
- Kiểm quyền khách: `assertCustomerVisible` / `assertCustomerEditable` trong `src/modules/customers/customer.access.ts`.
- `gh issue list --search "ghi chú"` ⇒ chỉ có #12. `gh pr list --search "note"` ⇒ không có.

## Câu hỏi mở
- Q1. (chặn) Giới hạn độ dài một ghi chú? — Đề xuất: 2.000 ký tự.
- Q2. (không chặn) Có cần sửa/xoá ghi chú không? — Đề xuất: chưa, để bản sau; ghi chú là nhật ký.
- Q3. (không chặn) Đặt ở tab mới hay trong tab "Thông tin"? — Đề xuất: khối "Ghi chú" cuối tab "Thông tin".

**Người trả lời (ví dụ):** Q1 đồng ý 2.000 · Q2 đồng ý · Q3 đồng ý.
