---
description: Ghi bài học từ phiên vào đúng chỗ (mục «Bài học» của CLAUDE.md), không trùng, có người duyệt. Dùng khi người nói "nhớ cái này", "ghi lại bài học".
---
Lọc bài học **không hiển nhiên** từ phiên và ghi vào đúng chỗ, đúng dạng, không trùng. Dùng ở bước dọn của BMAD và bất cứ khi nào người dặn "ghi lại".

## Ghi vào đâu (chọn một, hẹp nhất)

| Loại | Nơi ghi |
|---|---|
| Bẫy/luật riêng của một dự án (mã, test, CI, lược đồ) | `CLAUDE.md` của dự án, mục «Bài học», kèm `#issue` |
| Luật áp dụng nhiều dự án của bạn | Tệp luật chung của nhóm/cá nhân (nếu có), hoặc `~/.claude/CLAUDE.md` |
| Quyết định, trạng thái tạm của một việc | Issue GitHub (không phải tri thức bền) |
| Hợp đồng API, spec mà mã tham chiếu | Đặt cạnh mã hoặc `docs/` |

Bài học có số đo ⇒ ghi ngay trong commit sửa lỗi: triệu chứng · gốc rễ · cách nhận ra sớm · cách tránh.

## Bước 0 — Đọc

`CLAUDE.md` của dự án (mục «Bài học» và các luật hiện có) — biết dạng ghi và cái đã có.

## Bước 1 — Lọc

Chỉ giữ thứ thoả **cả 3**:
- **A. Không hiển nhiên:** không đọc mã thì không biết; lần sau vẫn có thể mắc.
- **B. Dùng lại được:** áp cho nhiều chức năng/module; là mẫu/luật, không phải bản vá một chỗ.
- **C. Có gốc trong phiên:** chỉ ra được khoảnh khắc sinh ra nó (lỗi vừa sửa, hành vi bất ngờ, quyết định người vừa chốt).

Mặc định 1–3 mục/phiên, tối đa 5. Một mục = một sự thật, không kể chuyện.
Bỏ: chi tiết cài đặt của việc vừa làm · thứ đọc mã là hiểu · lịch sử ("trước là X, giờ Y" ⇒ chỉ ghi Y) · thứ đã có.

## Bước 2 — Kiểm trùng (bắt buộc từng mục)

```bash
rg -n "<từ khoá>" CLAUDE.md docs/ -g '*.md'     # thử 2–3 từ khoá/biến thể
```

| Kết quả | Làm |
|---|---|
| Đã có, đúng, đủ | Bỏ (ghi "trùng") |
| Có nhưng thiếu/sai | Sửa mục đó, không thêm mục mới |
| Chưa có | Thêm vào nơi hẹp nhất |

## Bước 3 — Đề xuất (KHÔNG ghi trước khi người duyệt)

```
## Đề xuất lưu
### 1. <tên ngắn>
- Nơi ghi: <tệp, mục>
- Hành động: SỬA mục "X" / THÊM vào mục "Y"
- Nội dung (luật trước; ≤ 1 mệnh đề "— vì …" khi không hiển nhiên; kèm số đo + #issue):
  <bản nháp>
- Nguồn trong phiên: <khoảnh khắc sinh ra>
```

## Bước 4 — Ghi (sau khi người duyệt)

1. Ghi đúng nội dung đã duyệt bằng công cụ sửa tệp, không dán đè cả tệp.
2. Giữ `CLAUDE.md` ngắn (≤ ~120 dòng). Dài quá ⇒ chuyển chi tiết sang `docs/` rồi trỏ tới.
3. Kiểm lại: từ khoá chỉ xuất hiện **một lần** trong toàn bộ tri thức.
4. Quét bí mật: chỉ ghi tên biến + nơi lưu, không ghi giá trị.
5. Bài học đi cùng commit/PR sửa lỗi.

## Bước 5 — Báo cáo

```
## Đã lưu
- <mục> → <nơi> (SỬA/THÊM)

## Bỏ qua (lý do: trùng / hiển nhiên / chi tiết cài đặt / người từ chối)
- <mục>
```

## Cấm

- Ghi khi người chưa duyệt.
- Ghi bí mật (khoá, token, mật khẩu, dữ liệu khách).
- Ghi cùng một sự thật ở nhiều nơi.
- Ghi trạng thái tạm (việc đang treo, mốc ngày) vào tri thức bền.
