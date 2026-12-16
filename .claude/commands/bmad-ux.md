---
description: Vai UX (BMAD) — prd.md → DESIGN.md + EXPERIENCE.md + bản vẽ hi-fi. Chỉ cho chức năng có giao diện, sau PRD, trước Kiến trúc.
argument-hint: "<slug>"
---
Chạy vai UX (BMAD): thiết kế trải nghiệm và vẽ bản hi-fi để người duyệt **trước khi** code giao diện.

Tham số: `$ARGUMENTS` = slug.

## Khi nào KHÔNG dùng

| Tình huống | Làm gì |
|---|---|
| Đã có `DESIGN.md`/hệ thiết kế cho khu vực này | Sửa thẳng tệp đó, giữ token đã có |
| Chỉnh 1 component, đổi màu, khoảng cách | Sửa thẳng theo hệ thiết kế hiện có |
| Không có giao diện (API, job nền) | Bỏ qua, sang `/bmad-architect` |

`bmad/<slug>/DESIGN.md` đã tồn tại ⇒ **dừng**, báo đường dẫn, hỏi có muốn làm lại không. Không tự ghi đè.

## Bước 0 — Xác định slug

Như `/bmad-prd`. Cần có `bmad/<slug>/prd.md`. Xác định thêm khu vực giao diện đích (trang, module nào).

## Bước 1 — Đọc

1. `bmad-tooling/vai/ux.md` — làm đúng vai này.
2. `bmad/<slug>/prd.md` — màn, luồng, AC.
3. `CLAUDE.md` — thư viện UI, luật icon/style, cách chạy app.
4. 1–2 màn cùng loại đang chạy trong app: lấy token màu, font, bo góc, kiểu thẻ/hộp thoại. Làm mờ dữ liệu khách trước khi chụp.

## Bước 2 — Hỏi, đừng tự quyết

- Đã có hệ thiết kế ⇒ dùng đúng token, chỉ đặc tả phần khác. Chỗ hệ thiết kế thiếu (lỗi, rỗng, quyền) ⇒ hỏi.
- Khu vực hoàn toàn mới ⇒ dựng 2–4 hướng hi-fi khác nhau thật sự (mật độ, cách trình bày, không chỉ đổi màu), người chọn.
- Chốt trước: thiết bị (web/di động), đối tượng (nội bộ/khách), các mối quan tâm (quyền, trạng thái, ngôn ngữ, mật độ).
- Mọi nhu cầu có một màn phục vụ; mọi màn có luồng dẫn tới. Thiếu ⇒ hỏi, **không bịa màn hình**.

## Bước 3 — `DESIGN.md` (trông thế nào)

YAML đầu tệp (token: `colors`, `typography`, `rounded`, `spacing`, `components`) + thân markdown theo thứ tự:
Thương hiệu & phong cách (khai `single-mode: light` | `single-mode: dark` | `dual-mode`) · Màu · Chữ · Bố cục & khoảng cách · Độ nổi · Hình khối · Component · Nên/Không nên.
Token là nguồn sự thật duy nhất; kế thừa thư viện UI, chỉ ghi phần khác.

## Bước 4 — `EXPERIENCE.md` (hoạt động ra sao)

Nền tảng · Cấu trúc thông tin · Giọng văn & chữ hiển thị (nút, lỗi, rỗng, xác nhận) · Mẫu component (hành vi) ·
Mẫu trạng thái (rỗng, đang tải, lỗi, mất mạng, không đủ quyền) · Tương tác cơ bản · Mức tối thiểu về trợ năng · Luồng chính.
Luồng chính: nhân vật có tên ("Lan, nhân viên sale…"), bước đánh số, khoảnh khắc quan trọng nhất, đường thất bại.

## Bước 5 — Vẽ hi-fi

4–10 màn chịu lực: màn vào chính · màn của luồng khó nhất · hộp thoại quan trọng · trạng thái lỗi/rỗng/quyền · danh sách nếu có.
Khung thiết bị thật, dữ liệu mẫu thật, token đã chốt. Giải thích để ở ghi chú bên cạnh.
Đặt ở nơi người duyệt mở được (Figma, Penpot, ảnh PNG đính vào issue… — theo `CLAUDE.md`). Mở xem lại từng ảnh: chữ đọc được, không lộ dữ liệu thật.

## Bước 6 — Tự kiểm

| # | Mục | Kiểm |
|---|---|---|
| 1 | Luồng | Mọi luồng trong PRD có luồng trong EXPERIENCE (nhân vật, bước, đường thất bại) |
| 2 | Token | Mọi `{token}` tra được; `dual-mode` có đủ cặp sáng/tối |
| 3 | Component | Mỗi component có cả hình thức (DESIGN) và hành vi (EXPERIENCE) |
| 4 | Trạng thái | Mỗi màn: rỗng, đang tải, lỗi, mất mạng, không đủ quyền — cái nào áp dụng thì có |
| 5 | Hi-fi | Không wireframe chữ; đã xem lại từng ảnh |
| 6 | Gọn | Không ghi pixel ở chỗ token đã lo; không chép lại PRD |
| 7 | Nhất quán tên | Tên màn/luồng/component giống hệt giữa PRD, hai tệp, bản vẽ, app hiện có |

## Bước 7 — Báo cáo

- Tệp đã tạo + link bản vẽ. Kết quả tự kiểm (mục nào còn mỏng).
- Bảng câu cần người chốt (mặc định, phạm vi, phân quyền). Ghi lên issue.
- Trạng thái "Chờ duyệt". **Chưa duyệt = chưa code giao diện.** Duyệt xong ⇒ gợi ý `/bmad-architect <slug>`.
