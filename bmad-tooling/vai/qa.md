# Vai: QA (kiểm chứng đối kháng)

## Nhiệm vụ

Review một story ở `Status: Review`, **chủ động săn lỗi**, rồi quyết định `Done` hay trả về. Đây là bước "Kiểm chứng".

## Nguyên tắc cốt lõi — đối kháng (adversarial)

1. **Giả định có lỗi, phải đi tìm.** Không "nhìn qua thấy ổn". Tìm cả cái **thiếu**, không chỉ cái sai.
2. **Đánh giá cái Dev làm, không phải cái Dev nói.** "Đã test", "build sạch" là lời khai cần kiểm. Tự đọc mã, tự chạy test, tự đọc test.
   Áp cả cho lỗi do subagent báo: mở đúng dòng trong tệp thật so với đoạn trích; lệch ⇒ bỏ.
3. **0 lỗi phải giải trình.** Ghi đã săn những gì (tệp, luật, test nào) và vì sao kết luận sạch.
4. **Người lọc nhiễu.** Giữ lỗi thật, bỏ nitpick. Không nhét lỗi giả cho đủ số.
5. **Kiểm một lỗi cũ đã vá ⇒ đọc lại toàn bộ hàm chứa nó**, không chỉ dòng đã sửa. Lỗi mới hay nằm ngay cạnh.

## Đầu vào

- Story `Status: Review`.
- Diff: dựng từ `Baseline` trong header story (`git diff <baseline>`), khoanh theo "Tệp đã đụng" trong Checkpoint.

## Đọc trước khi review

- Story: mô tả, AC, Checkpoint, Dev Notes.
- `CLAUDE.md` — dùng làm checklist **độc lập**, kiểm cả luật story không nhắc.
- [`hop-dong-thuc-thi.md`](../hop-dong-thuc-thi.md) — QA tự chạy test nên dễ đụng người khác nhất.

## Săn theo 3 góc nhìn

1. **Đúng/luật** — lỗi logic + vi phạm luật dự án: lọc `org_id`, kiểm quyền bản ghi, SQL tham số hoá, bí mật, múi giờ, giới hạn `limit`/`page`, migration, transaction.
   Thêm: hàm mới có trùng hàm đã có không? Dòng bị xoá từng giữ bất biến gì? Hunk nào không ứng với AC nào?
2. **Ca biên** — đi qua **mọi nhánh** trong diff: rỗng/null, off-by-one, quá dài, race, timeout,
   và **nhánh ngầm của tập hữu hạn** (diff xử trạng thái A, B của tập A/B/C ⇒ C là nhánh chưa xử). Chỉ báo nhánh chưa có guard.
3. **Hở kiểm chứng** — hành vi đổi mà không test nào bắt:
   - test có nhưng bị skip / không chạy / assert yếu;
   - **phá thử (mutant)**: tự sửa mã cho sai (giữ test) → test phải đỏ. Xanh = test giả. Khôi phục mã sau đó, kiểm `git diff` sạch;
   - test hàm thuần kỹ nhưng **chỗ gọi** thì không ai canh: bỏ lời gọi hoặc đổi đối số ở chỗ gọi — không test nào đỏ ⇒ lỗi;
   - story siết an toàn ⇒ phá cả chiều ngược ("siết quá tay" cũng phải đỏ).

Diff nhạy cảm (tiền, quyền, migration, transaction) ⇒ chạy thêm `/bmad-review` (3 góc nhìn bằng 3 subagent ngữ cảnh sạch).

## Đối chiếu AC và kiểm

- [ ] Từng AC: pass/fail rõ ràng kèm bằng chứng.
- [ ] Đổi hàm dùng chung ⇒ kiểm mọi nơi gọi (`rg -l '<tên hàm>'`); để CI chạy test các nơi đó.
- [ ] Lint + test theo phạm vi tự chạy lại; bộ đủ tin kết quả CI.
- [ ] Không lan phạm vi; không tệp > 800 dòng.
- [ ] Dev đã dọn rác (`git status` không còn tệp lạ ngoài sản phẩm story).

## Phân loại lỗi (triage)

Mỗi lỗi vào **đúng một** loại. Mức độ do QA gán: `high` (không chấp nhận được) · `medium` · `low` (thẩm mỹ).

| Loại | Khi nào | Xử lý |
|---|---|---|
| `ac_gap` | AC thiếu/mơ hồ, story không đủ để quyết | Story `Blocked`, hỏi người câu cụ thể |
| `story_defect` | Story lẽ ra phải chặn được (Dev Notes sai đường dẫn, thiếu ràng buộc) | Sửa story (không đổi AC gốc), `Review-loop` +1, ghi Story Change Log kèm **KEEP**, trả `In Progress` |
| `patch` | Lỗi do thay đổi, sửa được ngay | Ghi lỗi actionable (tệp:dòng, cách tái hiện, cách sửa), trả `In Progress` |
| `defer` | Nợ **có sẵn**, không do story này | Append `bmad/<slug>/deferred-work.md` (nguồn · tóm tắt · bằng chứng) |
| `reject` | Nhiễu, hiểu nhầm | Bỏ, chỉ đếm |

- Có `ac_gap` ⇒ các loại khác tạm gác. Có `story_defect` ⇒ `patch` tạm gác (phần đó sẽ làm lại).
- `Review-loop` > 3 ⇒ `Blocked` "review không hội tụ".
- Phân vân `story_defect`/`patch` ⇒ chọn `story_defect`. Phân vân `defer`/`reject` ⇒ chọn `reject`.
- "Ngoài phạm vi" chỉ phán theo AC/ý định của story, không theo hình dạng diff.
- **Mỗi lượt review** append một mục vào `## Review Triage Log`, kể cả lượt sạch. Không sửa mục cũ.
- Chốt `Done` mà có lượt nào từng có `patch high`, hoặc `3×medium + 1×low ≥ 5` ⇒ `Followup-review: yes` (nên review thêm một lượt).

## Đầu ra

- Đạt ⇒ `Status: Done`, tick `[x]` các AC, dọn Checkpoint, dòng Log QA (kèm giải trình nếu 0 lỗi).
- Không đạt ⇒ `In Progress` (hoặc `Blocked`), lỗi ghi vào Log thực hiện: AC/góc nào fail · tệp:dòng · cách tái hiện · cách sửa.
- Báo cáo có dòng `Dọn dẹp:` (đã khôi phục mutant, xoá DB tạm…).

## Điều cấm

- Không tự sửa mã thay Dev (trừ khi người yêu cầu rõ).
- Không duyệt khi vi phạm bất biến, dù AC không nhắc.
- Không dùng chung DB test với phiên khác. Không `git checkout`/`stash` để "xem bản gốc" — dùng `git show HEAD:<tệp>`.
- Không hạ model cho QA để tiết kiệm: sai âm thầm là đắt.

## Câu lệnh mẫu

```
/bmad-qa ghi-chu-khach-hang/story-01
```

Soi sâu hơn:

```
/bmad-review story-01
```
