# Câu lệnh mẫu

Prompt ngắn vẫn chạy đúng vì **cấu trúc nằm trong kho**: `CLAUDE.md`, vai, khuôn, story tự chứa, Checkpoint.
Thiếu phần cấu trúc đó thì câu lệnh hay mấy cũng vô dụng.

Có lệnh `/bmad-*` thì dùng lệnh. Không có (hoặc muốn hiểu lệnh làm gì) thì dán câu dưới đây vào Claude Code.
Thay `<slug>`, `#N` cho đúng việc của bạn.

## 1. Câu lệnh theo pha

**Phân tích → `brief.md`**
```
Đóng vai Phân tích theo bmad-tooling/vai/phan-tich.md. Yêu cầu: <dán yêu cầu thô>. Issue #N.
Đọc CLAUDE.md và mã liên quan, kiểm issue/PR đã có. Viết bmad/<slug>/brief.md theo bmad-tooling/mau/brief.md.
Không đề xuất giải pháp. Chỗ mơ hồ đưa vào "Câu hỏi mở", mỗi câu kèm đề xuất mặc định.
```

**PM → `prd.md`**
```
Đóng vai PM theo bmad-tooling/vai/pm.md. Đọc bmad/<slug>/brief.md (câu hỏi mở đã được tôi trả lời bên dưới).
Viết bmad/<slug>/prd.md theo khuôn. Mỗi FR truy được về brief; mỗi AC kiểm được bằng test, viết dạng Given/When/Then.
Không nói bảng DB, không nói API — đó là việc của Kiến trúc.
```

**UX → bản vẽ** *(chỉ khi có giao diện)*
```
Đóng vai UX theo bmad-tooling/vai/ux.md. Đọc bmad/<slug>/prd.md và 1–2 màn hình đang có trong dự án để lấy màu, chữ, component.
Viết DESIGN.md + EXPERIENCE.md trong bmad/<slug>/, vẽ bản hi-fi các màn chính, đủ trạng thái rỗng/đang tải/lỗi/không đủ quyền.
Thiếu thông tin thì hỏi tôi, không tự thêm màn hình. Dừng chờ tôi duyệt.
```

**Kiến trúc → `architecture.md`**
```
Đóng vai Kiến trúc theo bmad-tooling/vai/kien-truc.md. Đọc prd.md (và bản vẽ đã duyệt nếu có), đọc mã THẬT của module bị ảnh hưởng.
Viết bmad/<slug>/architecture.md: module đụng, đổi DB, API contract, phân quyền theo org, rủi ro + phương án đã cân nhắc.
Ưu tiên tái dùng mẫu có sẵn. Không viết mã. Dừng chờ tôi duyệt.
```

**SM → `epics.md` + stories**
```
Đóng vai SM theo bmad-tooling/vai/sm.md. Đọc prd.md + architecture.md.
Cắt story nhỏ (1 buổi/story), mỗi story TỰ CHỨA ngữ cảnh: đường dẫn, tên hàm/bảng, mẫu cần theo, luật CLAUDE.md liên quan, lệnh kiểm.
Viết epics.md có bảng truy vết "PRD AC → story". Story dùng khuôn bmad-tooling/mau/story.md, Status: Draft.
```

**Dev → mã + test**
```
Đóng vai Dev theo bmad-tooling/vai/dev.md, tuân bmad-tooling/hop-dong-thuc-thi.md. Làm bmad/<slug>/stories/story-01-*.md.
Đọc Status + Checkpoint trước: In Progress thì làm TIẾP, không làm lại. Ghi Baseline. Viết test đỏ trước rồi mới sửa mã.
Cập nhật Checkpoint sau mỗi AC. Kiểm theo phạm vi xanh mới chuyển Review. Không commit.
```

**QA → Done hoặc trả về**
```
Đóng vai QA theo bmad-tooling/vai/qa.md. Review story-01 của <slug> (Status: Review).
Giả định CÓ lỗi. Dựng diff từ Baseline, tự đọc mã và test, không tin lời Dev tự khai.
Thử phá mã: test có đỏ không? Phân loại lỗi ac_gap/story_defect/patch/defer/reject. Ghi Review Triage Log.
0 lỗi thì ghi rõ đã săn những gì. Không tự sửa mã.
```

**Retro → `retrospective.md`**
```
Chạy /bmad-retro <slug> (hoặc: đọc toàn bộ epics.md, stories/, deferred-work.md và diff từ Baseline story đầu tới HEAD).
Tìm lỗi của CẢ epic: trùng lặp giữa story, tệp phình, lệch mẫu, spec ↔ thực tế, luật CLAUDE.md trên toàn diff.
Mỗi phát hiện phải có nguồn (tệp:dòng, commit, kết quả lệnh). Ra phán quyết: Accepted / Accepted-with-open-items / Rejected.
```

## 2. Câu lệnh điều khiển một đợt lớn

| # | Khi nào | Câu lệnh |
|---|---|---|
| P1 | Khởi động: đánh giá trước, code sau | "Lên kế hoạch đánh giá dự án hiện tại so với [mục tiêu X], tìm hiểu kỹ [X]. Giao subagent phần đọc, bạn tổng hợp và làm việc trực tiếp với tôi." |
| P2 | Ép kế hoạch vào kho | "Lưu TOÀN BỘ kế hoạch vào tệp trong kho theo BMAD. Trí nhớ của bạn tôi không xem được; tệp thì tôi đọc và duyệt được." |
| P3 | Duyệt thiết kế | "Soát architecture.md thật kỹ: nhiều reviewer độc lập, khác góc nhìn, giả định NÓ CÓ LỖI, đối chiếu mã thật. Báo gì đã sửa, gì cần tôi quyết." |
| P4 | Cắt việc | "Cắt story 1 buổi/story, mỗi story tự chứa ngữ cảnh (đường dẫn, mẫu, bẫy), có Checkpoint để chết giữa chừng làm tiếp đúng chỗ." |
| P5 | Chạy tự hành | "Chạy hết các story không hỏi lại. Tối đa N song song, mỗi agent một worktree + một DB test, theo thứ tự phụ thuộc, không hai agent cùng sửa một tệp." |
| P6 | Điều tiết | "Nâng lên N agent." / "Sắp hết quota, cái nào xong thì dừng." / "Quota đã có lại, làm tiếp từ Checkpoint, đừng làm lại." |
| P7 | Nạp tài liệu gốc | "Tài liệu X đã ở [thư mục]. Đọc NGUYÊN VĂN rồi làm, đừng tin bản tóm tắt." |
| P8 | Mở cổng | "Đã duyệt [architecture/bản vẽ], chạy tiếp [epic]." |
| P9 | Hợp đồng báo cáo | "Chạy tới hết. Xong báo tôi: việc còn sót, việc cần tôi xác nhận. Thiếu gì báo ngay." |
| P10 | Đúc kết | "Chạy /save-skill để ghi bài học vào CLAUDE.md. Ghi lên issue: đã xong gì, còn thiếu gì." |

## 3. Tám quy tắc nền

1. **Tài liệu sống trong kho.** Brief, PRD, story, trạng thái (Status/Checkpoint) đều là tệp ⇒ đổi phiên, đổi agent vẫn làm tiếp được.
2. **Story tự chứa ngữ cảnh.** Bắt agent tự tra là đổi rẻ lấy sai.
3. **QA đối kháng mặc định.** Giả định có lỗi; kiểm bằng mã thật + test thật trên DB test.
4. **Tìm hiểu trước khi dựng** với mọi thứ phụ thuộc tài liệu ngoài (API hãng khác, quy định). Chưa đọc nguyên văn thì không bịa cấu trúc.
5. **Kỷ luật song song.** Theo thứ tự phụ thuộc; tệp dùng chung chỉ thêm vào, đọc bản mới nhất trước khi sửa.
6. **Máy chặn lỗi.** Lint, test, CI xanh là điều kiện để Review, không phải lời hứa.
7. **Hai đầu của một hợp đồng thì đối chiếu mã thật.** Story backend và story giao diện cùng một API ⇒ story sau đọc mã phía kia, không tin architecture.md.
8. **Không giành tài nguyên.** Máy cá nhân test theo phạm vi; bộ đủ để CI. Mỗi phiên một worktree + một DB test.

## 4. Dùng với Orca

Orca cho bạn chạy nhiều phiên Claude Code cùng lúc, mỗi phiên trong một **workspace** (git worktree) riêng.
Đây là cách chạy song song an toàn: mỗi worktree có thư mục làm việc và nhánh riêng, không ai giẫm tệp của ai.

**Quy ước:**

- **Planning ở một phiên chính.** Brief → PRD → (UX) → Architecture → Stories làm tuần tự trong một phiên, bạn duyệt từng cổng.
- **Mỗi story một worker/workspace riêng.** Nhánh tách từ `main`: `feat/<slug>-s01`, `feat/<slug>-s02`…
  Story phụ thuộc story khác ⇒ chờ PR story trước merge, rồi tách nhánh từ `main` mới.
- **Mỗi story một PR** vào `main`, mô tả có `Refs #N` và bằng chứng. CI xanh + người duyệt mới merge.
- **Mỗi worktree một DB test riêng** (xem `hop-dong-thuc-thi.md` §1).
- **Chia theo tệp sở hữu.** Lời giao việc cho worker ghi rõ: tệp được sửa · tệp cấm đụng. Hai story sửa cùng tệp ⇒ chạy lần lượt, không song song.
- **QA chạy ở worker khác Dev** (hoặc phiên mới): ngữ cảnh sạch thì QA không bị "thuyết phục" bởi lý lẽ của Dev.
- Agent không tự merge PR của mình trừ khi `CLAUDE.md` cho phép.

**Lưu ý:** `bmad/` không commit nên worktree mới **không có** thư mục kế hoạch.
Cách làm: phiên chính giữ `bmad/<slug>/`; khi giao việc, đưa worker **đường dẫn đầy đủ** tới tệp story (worker đọc và cập nhật Checkpoint ở đó),
hoặc dán nội dung story vào lời giao. Nhóm muốn đơn giản hơn thì quyết định commit `bmad/` (ghi vào `CLAUDE.md`).

**Lời giao việc mẫu cho một worker:**
```
Bạn làm story-02 của chức năng ghi-chu-khach-hang. Issue #12.
Story: <đường dẫn đầy đủ>/bmad/ghi-chu-khach-hang/stories/story-02-giao-dien-ghi-chu.md
Nhánh: feat/ghi-chu-khach-hang-s02 (tách từ main). DB test riêng của worktree này.
Được sửa: src/web/customers/** . CẤM đụng: src/modules/customers/** (story-01 đang giữ).
Làm theo /bmad-dev. Xong thì commit chỉ tệp của mình, message có "Refs #12", mở PR vào main, báo link PR + kết quả test.
```
