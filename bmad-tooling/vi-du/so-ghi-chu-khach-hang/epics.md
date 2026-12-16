# Epics: Sổ ghi chú khách hàng

> Trạng thái: Planning

> VÍ DỤ — không phải chức năng thật.

Issue: #12

## Flag mở (cần người chốt)
- (không có)

## Epic 1: API ghi chú
Mục tiêu: thêm và đọc ghi chú qua API, đúng phạm vi tổ chức và quyền khách, có test.
Stories: story-01

## Epic 2: Khối "Ghi chú" trên màn khách
Mục tiêu: sale thêm và xem ghi chú ngay trong tab "Thông tin".
Stories: story-02

## Bảng truy vết PRD → story
| Nguồn | Story / AC nhận | Ghi chú |
|---|---|---|
| FR1 | story-01 AC1–AC4 · story-02 AC1 |  |
| FR2 | story-01 AC5–AC6 · story-02 AC2, AC4 |  |
| FR3 | story-02 AC1 |  |
| NFR1 | story-01 AC4, AC5 |  |
| NFR2 | story-01 AC7 |  |
| NFR3 | story-02 AC3 |  |
| NFR4 | story-01 AC6 |  |
| AC1 | story-01 AC1 · story-02 AC1 |  |
| AC2, AC3 | story-01 AC2, AC3 |  |
| AC4 | story-01 AC4 · story-02 AC5 |  |
| AC5 | story-01 AC5 |  |
| AC6 | story-01 AC6 |  |
| AC7 | story-02 AC3 |  |
| AC8 | story-02 AC4 |  |
| QĐ1 | story-01 (không có cột/route sửa) |  |
| QĐ2 | story-02 AC3 |  |
| QĐ3 | story-01 AC7 |  |

## Thứ tự & phụ thuộc
- story-01 → story-02 (story-02 gọi API của story-01).
- Hai story sửa tệp khác nhau (backend vs web) nhưng story-02 cần API thật để kiểm trên trình duyệt ⇒ chạy lần lượt.

Ghi chú cách cắt: epic đụng 3 tầng (DB, backend, web). Theo luật "story xuyên tầng", có thể cắt story-01 thật mỏng
(chỉ POST + GET tối thiểu + một ô nhập thô) rồi đắp dần. Ví dụ này đủ nhỏ nên chia theo tầng; chức năng lớn hơn thì nên đi xuyên tầng trước.
