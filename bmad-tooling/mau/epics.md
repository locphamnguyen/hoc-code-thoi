# Epics: <tên chức năng>

> Trạng thái: Planning
<!-- Planning | In-progress | Blocked(<lý do>) | DONE-removable
     DONE-removable khi: mọi story Done, CI xanh, mã đã merge, 0 flag mở, retro đã chạy. -->

> Khuôn trống. Chép vào `bmad/<slug>/epics.md`. Cách viết: `bmad-tooling/vai/sm.md`.

Issue: #<số>

## Flag mở (cần người chốt)
<!-- Mỗi dòng: câu hỏi · ai chốt · ảnh hưởng story nào. Còn flag mở ⇒ chưa DONE. -->
- (không có)

## Epic 1: <tên>
Mục tiêu: 
Stories: story-01, story-02

## Epic 2: <tên>
Mục tiêu: 
Stories: story-03

## Bảng truy vết PRD → story
<!-- Mỗi FR, NFR, AC của PRD và mỗi quyết định trong architecture có ≥ 1 dòng. -->
| Nguồn | Story / AC nhận | Ghi chú |
|---|---|---|
| FR1 | story-01 AC1 |  |
| AC1 | story-01 AC1 |  |
| QĐ1 (architecture) | story-01 Dev Notes |  |
| FR9 | — | không làm: <lý do> |

## Thứ tự & phụ thuộc
- story-01 → story-02 (story-02 dùng API của story-01)
