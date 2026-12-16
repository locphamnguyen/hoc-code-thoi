# Ví dụ: Sổ ghi chú khách hàng

Ví dụ **giả lập** để xem một chức năng đi qua BMAD trông thế nào. Không phải dự án thật.
Chuyển thể từ một ví dụ thật trong dự án ZCRM (ghi chú nhanh cho liên hệ), đã bỏ chi tiết riêng.

**Giả định dự án:** app quản lý khách hàng nhiều tổ chức (multi-tenant), backend TypeScript + Express + PostgreSQL,
web React. Cấu trúc module: `src/modules/<ten>/` gồm `*.route.ts` → `*.service.ts` → `*.repository.ts`.
Stack của bạn khác thì đọc ví dụ để lấy **cách viết**, không chép đường dẫn.

| Thứ tự | Tệp | Vai |
|---|---|---|
| 1 | [brief.md](brief.md) | Phân tích |
| 2 | [prd.md](prd.md) | PM |
| — | *(bỏ qua UX trong ví dụ: panel nhỏ dùng lại component sẵn có — xem ghi chú trong prd)* | UX |
| 3 | [architecture.md](architecture.md) | Kiến trúc |
| 4 | [epics.md](epics.md) | SM |
| 5 | [stories/story-01-api-ghi-chu.md](stories/story-01-api-ghi-chu.md) | SM viết, Dev/QA làm |
| 6 | [stories/story-02-panel-ghi-chu.md](stories/story-02-panel-ghi-chu.md) | SM viết, Dev/QA làm |

Đọc theo thứ tự. Để ý: mỗi tệp sau **truy được** về tệp trước (FR → brief, AC → FR, story → AC).
