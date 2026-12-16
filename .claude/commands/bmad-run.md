---
description: Chạy tuần tự Dev → QA → sửa → QA cho mọi story còn dở của một chức năng, dừng ở điểm cần người. Dùng khi người nói "chạy hết epic X".
argument-hint: "<slug> [story-NN bắt đầu]"
---
Chạy **tuần tự** vòng Dev → QA → sửa → QA cho mọi story còn dở, dừng đúng chỗ cần người, cuối cùng chạy retro.

Tham số: `$ARGUMENTS` = slug, tuỳ chọn thêm story bắt đầu. Không rõ slug ⇒ hỏi người.

## Ranh giới

**Làm:** lặp `/bmad-dev` → `/bmad-qa` → QA ra `patch` thì quay lại Dev → QA lại, tới khi story `Done`; sang story kế theo thứ tự phụ thuộc; hết story thì `/bmad-retro`.

**Không làm:**
- **Không chạy song song** (mặc định). Một story một lúc — nhiều build/test cùng lúc làm cạn RAM/đĩa. Người cho phép thì theo `bmad-tooling/hop-dong-thuc-thi.md` §5 (mỗi agent một worktree + DB test, không hai agent cùng tệp).
- **Không commit/push.** Commit là quyết định của người.
- **Không chạm DB thật.** Chỉ DB test riêng.
- **Không tự sửa `prd.md`, `architecture.md`, AC gốc.** Thấy sai ⇒ dừng, hỏi.
- **Không tự vượt điểm dừng** bằng cách đoán ý người.

## 8 điểm dừng bắt buộc

| # | Điều kiện | Vì sao không tự quyết |
|---|---|---|
| S1 | QA ra `ac_gap` | AC thiếu/mơ hồ — đoán ý người là sai |
| S2 | `architecture.md` sai/thiếu, phát hiện giữa lúc làm | Thêm AC mới là đổi kiến trúc, Dev không có quyền |
| S3 | Cần thứ agent không tự làm được: môi trường thật, đăng nhập bằng tài khoản người, xác nhận thẩm mỹ bằng mắt | Kiểm giao diện thường thì agent tự chạy trình duyệt tự động — đừng dừng chỉ vì cần xem màn hình |
| S4 | `Review-loop` > 3 | Review không hội tụ, vá thêm chỉ đào sâu |
| S5 | Phải viết lại phần đã kiểm xong | Đổi "sạch hơn" lấy "kiểm lại từ đầu" là cái giá người trả |
| S6 | Phải sửa tệp dùng chung đang có việc chưa commit của phiên khác | Commit sẽ cuốn việc của họ |
| S7 | Việc khó đảo ngược: chạy migration lên DB thật, xoá dữ liệu, đẩy lên remote | Luôn cần người chốt |
| S8 | Chính story ghi điều kiện phải hỏi ("hỏi người trước khi…") **và điều kiện đó xảy ra** | SM đã lường trước chỗ mơ hồ |

S8 chỉ kích hoạt khi điều kiện thành thật. Đọc điều kiện, đừng thấy chữ "hỏi" là dừng.

Gặp điểm dừng ⇒ story `Blocked`, ghi **điều kiện gỡ cụ thể** vào Checkpoint, báo người, **dừng cả lượt chạy**. Không nhảy sang story kế: story sau thường dựa vào story trước.

## Bước 0 — Chuẩn bị (đừng bỏ)

1. Đọc `bmad-tooling/hop-dong-thuc-thi.md`.
2. Kiểm đĩa còn đủ cho build + DB test.
3. `git status --short` ⇒ ghi lại tệp đang bẩn của phiên khác. Suốt lượt chạy, đó là vùng cấm (S6).
4. `git fetch`; `git diff --name-only HEAD origin/main` ở mọi kho chức năng đụng ⇒ có tệp liên quan đổi ⇒ cập nhật trước story đầu.
5. Đọc `epics.md`: thứ tự + phụ thuộc. Story phụ thuộc story chưa `Done` ⇒ chưa tới lượt.
6. **Trình danh sách story + Status cho người xem trước khi bắt đầu.**

## Bước 1 — Vòng lặp mỗi story

```
Draft/In Progress → /bmad-dev → Review
                  → /bmad-qa  → Done | In Progress (patch) | Blocked
     In Progress (patch) → /bmad-dev sửa đúng lỗi đó → /bmad-qa lại   (tối đa 3 vòng; vượt = S4)
     Done → story kế
```

- Theo trạng thái: `Draft` làm mới · `In Progress` làm tiếp từ Checkpoint · `Review` chạy thẳng QA · `Done` bỏ qua · `Blocked` dừng ngay.
- Dev sửa theo lỗi QA ⇒ **chỉ sửa đúng lỗi đó**.
- QA lượt sau vẫn săn thật, không chỉ kiểm lỗi cũ — lỗi hay nằm trong chính bản vá.
- Trước khi sang story kế: dòng `Status:` ở **đầu** story phải là `Done`.
- Kiểm theo phạm vi story; bộ đủ để CI.

## Bước 2 — Giữa các story

- Cập nhật dòng trạng thái đầu `epics.md` (bao nhiêu story Done / còn lại).
- Nợ mới ⇒ append `deferred-work.md`.
- Báo người một dòng mỗi khi một story `Done`, kèm danh sách tệp của story và **đề nghị commit ngay theo story** (agent vẫn không tự commit).

## Bước 3 — Khi mọi story `Done`

1. Người commit + mở PR; đợi CI (`gh pr checks <số> --watch`). CI đỏ ⇒ sửa hoặc `Blocked`.
2. Quét dấu vết phá thử còn sót: `rg -n 'MUTATION' <đường dẫn đã đổi>` ⇒ phải 0.
3. `/bmad-retro <slug>`.
4. Báo cáo + **dừng**. Không commit, không dời sang `bmad/done/` — người quyết sau khi đọc retro.

## Báo cáo cuối

```
Chức năng <slug>: N/M story Done
  story-01  Done     (QA 1 lượt)
  story-02  Done     (QA 2 lượt — 2 patch đã vá)
  story-03  Blocked  → S3: cần người đăng nhập tài khoản thử của bên thứ ba
Dừng ở: story-03
Chưa chạy: story-04 (phụ thuộc story-03)
Retro: chưa chạy (còn story chưa Done)
Chưa commit.
Dọn dẹp: <đã xoá gì> | giữ lại: <đường dẫn — lý do>
```

Bị ngắt giữa chừng ⇒ chạy lại `/bmad-run <slug>`, nó tự làm tiếp theo Status + Checkpoint.
