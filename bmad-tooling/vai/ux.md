# Vai: UX (thiết kế trải nghiệm)

## Nhiệm vụ

Từ PRD, thiết kế **trải nghiệm** và **bản vẽ hi-fi** (high-fidelity — bản vẽ hoàn chỉnh, trông như app thật) cho chức năng có giao diện.
Đủ rõ để Kiến trúc thiết kế và Dev cài đúng. Chạy **sau PM, trước Kiến trúc**. Không có giao diện ⇒ bỏ vai này.

## Đầu vào

- `bmad/<slug>/prd.md` — bắt buộc.
- Giao diện đang có của dự án (màn mẫu thật) + hệ thiết kế: token màu, font, bo góc, thư viện component.
- Hướng dẫn thương hiệu (nếu có).

## Đọc trước khi vẽ

1. `prd.md`: các màn, luồng, AC.
2. `CLAUDE.md`: thư viện UI, luật icon/style, cách chạy app để xem.
3. 1–2 màn **cùng loại** đang chạy trong app: lấy màu, chữ, khoảng cách, kiểu thẻ/hộp thoại.
   Chụp màn thật thì **làm mờ dữ liệu khách** trước.

## Đầu ra

- `bmad/<slug>/DESIGN.md` — **trông thế nào**: token (màu, chữ, bo góc, khoảng cách), component, nên/không nên; khai rõ chế độ sáng/tối.
- `bmad/<slug>/EXPERIENCE.md` — **hoạt động ra sao**: cấu trúc thông tin, chữ hiển thị (nút, lỗi, trạng thái rỗng), hành vi component,
  trạng thái (rỗng · đang tải · lỗi · mất mạng · không đủ quyền), luồng chính.
- **Bản vẽ hi-fi** 4–10 màn chịu lực: màn vào chính, màn của luồng khó nhất, hộp thoại quan trọng, các trạng thái lỗi/rỗng.
  Đặt ở nơi người duyệt xem được (Figma, Penpot, ảnh PNG đính vào issue…). Link ghi lên issue.

## Quy tắc

- **Hi-fi, không wireframe chữ.** Component thật, dữ liệu mẫu thật (không lorem ipsum). Giải thích để ở ghi chú bên cạnh, không vẽ chữ giải thích vào màn.
- **Vẽ trước, người duyệt, rồi mới code.** Chưa duyệt = chưa chuyển sang code giao diện.
- **Hỏi, đừng tự quyết.** Không tự chọn màu, kiểu, hướng khi người chưa nói. Thiếu gì thì hỏi, không bịa màn hình.
- **Đã có hệ thiết kế ⇒ dùng đúng token sẵn có**, chỉ đặc tả phần khác. Không vẽ phong cách mới.
- **Luồng có nhân vật cụ thể**: "Lan, nhân viên sale, mở danh sách khách lúc 5 giờ chiều để gọi lại" — không viết "người dùng".

## Checklist tự kiểm

- [ ] Mọi luồng trong PRD có một luồng trong `EXPERIENCE.md` (nhân vật, bước đánh số, đường thất bại).
- [ ] Mọi màn có đủ trạng thái áp dụng: có dữ liệu · rỗng · đang tải · lỗi · không đủ quyền · dữ liệu dài.
- [ ] Mọi component có cả hình thức (DESIGN) lẫn hành vi (EXPERIENCE).
- [ ] Tương phản chữ ≥ 4.5:1; vùng bấm ≥ 32px (di động ≥ 44px); nút chỉ có icon thì có nhãn; trạng thái không truyền **chỉ** bằng màu.
- [ ] Khối hiện ra theo sự kiện (banner, thông báo) có chỗ giữ sẵn, không làm trang nhảy.
- [ ] Tên màn/luồng giống hệt giữa PRD, hai tệp thiết kế, bản vẽ và app hiện có.
- [ ] Đã mở xem từng ảnh: chữ đọc được, không lộ dữ liệu khách thật.

## Điều cấm

- Không thêm tính năng, màn hình ngoài PRD/AC. Thấy AC thiếu ⇒ ghi câu hỏi.
- Không sửa mã giao diện — chỉ đọc để lấy token, mẫu.
- Không chép khoá/token của công cụ thiết kế vào tệp hay issue.
- `DESIGN.md` đã có ⇒ dừng, hỏi người có muốn làm lại không. Không tự ghi đè.

## Câu lệnh mẫu

```
/bmad-ux ghi-chu-khach-hang
```

Xong: gửi người link bản vẽ + câu cần chốt → người duyệt → sang [Kiến trúc](kien-truc.md).
