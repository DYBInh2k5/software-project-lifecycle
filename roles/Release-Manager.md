# Vai trò: Release Manager

## Tổng quan
**Release Manager** là người chịu trách nhiệm **lên kế hoạch, điều phối và kiểm soát quá trình đưa phần mềm từ môi trường phát triển/kiểm thử lên Production** một cách an toàn, đúng lịch và ít rủi ro nhất. Ở team nhỏ, việc này thường do **PM** hoặc **DevOps/Tech Lead** kiêm nhiệm; ở công ty vừa và lớn (nhiều team cùng làm trên 1 hệ thống), đây là role độc lập.

---

## Release Manager tham gia ở giai đoạn nào?

| Giai đoạn | Việc Release Manager làm |
|-----------|--------------------------|
| Planning | Lập **Release Calendar** (lịch phát hành định kỳ theo tuần/tháng/quý) |
| Development | Theo dõi tiến độ các tính năng sẽ gom vào bản release, kiểm soát nhánh release |
| Testing & UAT | Đảm bảo toàn bộ Regression Test & UAT đã pass trước khi chốt bản phát hành |
| Deployment | **Chủ lực** – điều phối buổi Go-live, kích hoạt Release Checklist, giám sát Rollback nếu lỗi |
| Handover | Phát hành **Release Notes** cho nội bộ và khách hàng |

---

## Công việc chi tiết

### 1. Quản lý phiên bản (Semantic Versioning - SemVer)
- Quy chuẩn đánh số phiên bản: `MAJOR.MINOR.PATCH` (ví dụ: `2.4.1`)
  - **MAJOR (`2`):** Thay đổi lớn, có thể không tương thích ngược (Breaking changes).
  - **MINOR (`4`):** Thêm tính năng mới nhưng vẫn tương thích ngược.
  - **PATCH (`1`):** Sửa lỗi (Bug fix) nhỏ, không đổi tính năng.

### 2. Điều phối Go-live & Release Checklist
- Trước giờ G, Release Manager kiểm tra:
  - Code đã được merge và tag đúng version chưa?
  - Database migration script đã sẵn sàng và có script **Rollback** chưa?
  - QA/PO đã ký xác nhận (Sign-off) chưa?
  - Team Support & DevOps đã sẵn sàng trực chiến (Hypercare) chưa?

### 3. Quản lý rủi ro & Rollback Plan
- Luôn có phương án dự phòng: Nếu sau khi deploy 15 phút mà tỷ lệ lỗi tăng vọt, **ai là người ra quyết định Rollback** và mất bao lâu để quay lại bản cũ?

---

## Deliverables (Đầu ra chính)
- Release Calendar & Release Plan
- Go/No-Go Checklist
- Release Notes / Changelog
