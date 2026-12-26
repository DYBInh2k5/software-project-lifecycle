# Vai trò: Release Manager

## Tổng quan
**Release Manager** là người chịu trách nhiệm **lên kế hoạch, điều phối và kiểm soát quá trình đưa phần mềm từ môi trường phát triển/kiểm thử lên Production** một cách an toàn, đúng lịch và ít rủi ro nhất. Ở team nhỏ, việc này thường do **PM** hoặc **DevOps/Tech Lead** kiêm nhiệm; ở công ty vừa và lớn (nhiều team cùng làm trên 1 hệ thống), đây là role độc lập.

---

## Release Manager tham gia ở giai đoạn nào?

| Giai đoạn | Việc Release Manager làm |
|-----------|--------------------------|
| Planning | Lập **Release Calendar** (lịch phát hành định kỳ theo tuần/tháng/quý) |
| Development | Theo dõi tiến độ các tính năng sẽ gom vào bản release, kiểm soát nhánh release (Code Freeze) |
| Testing & UAT | Đảm bảo toàn bộ Regression Test & UAT đã pass trước khi chốt bản phát hành |
| Deployment | **Chủ lực** – điều phối buổi Go-live, kích hoạt Release Checklist, giám sát Rollback nếu lỗi |
| Handover | Phát hành **Release Notes** cho nội bộ, team Support và khách hàng |

---

## Công việc chi tiết

### 1. Quản lý phiên bản (Semantic Versioning - SemVer)
Quy chuẩn đánh số phiên bản `MAJOR.MINOR.PATCH` (ví dụ: `v2.4.1`):
- **MAJOR (`2`):** Thay đổi kiến trúc lớn, không tương thích ngược (Breaking changes).
- **MINOR (`4`):** Thêm tính năng mới nhưng vẫn tương thích ngược.
- **PATCH (`1`):** Vá lỗi (Bug fix) hoặc cập nhật bảo mật nhỏ.

### 2. Điều phối Go-live & Go/No-Go Checklist
Trước giờ G (thường họp **Go/No-Go Meeting** trước 1–2 ngày), Release Manager kiểm tra:
- [ ] Tất cả tính năng trong scope đã merge vào nhánh `release` và đóng băng code (**Code Freeze**)?
- [ ] QA đã hoàn thành **Regression Test** và không còn bug mức Critical/High?
- [ ] PO/Khách hàng đã ký **UAT Sign-off**?
- [ ] Database migration script đã test chạy thử trên bản sao dữ liệu Production chưa?
- [ ] Đã có **Rollback Plan** (kịch bản quay lui) nếu triển khai thất bại?
- [ ] Team Support & CSKH đã nhận **Release Notes** để biết có gì mới khi khách hàng hỏi?

### 3. Điều phối Rollback & Post-Release
- Trong phòng trực chiến (**War Room**) lúc Go-live: Nếu sau khi deploy 15–30 phút mà tỷ lệ lỗi HTTP 500 tăng vọt hoặc tính năng thanh toán chết, Release Manager là người hô lệnh kích hoạt **Rollback** ngay lập tức thay vì để Dev cố sửa nóng trên Production.

---

## Cách phối hợp với các role khác
- **Với Dev / Tech Lead:** Kiểm soát danh sách Pull Request được phép vào bản release, xử lý xung đột (merge conflict) giữa các team.
- **Với QA:** Xin xác nhận chất lượng (QA Sign-off) trước khi cho phép deploy.
- **Với DevOps:** Phối hợp thực thi lệnh deploy, theo dõi biểu đồ hệ thống (CPU, RAM, Error Rate) sau khi phát hành.

---

## Deliverables (Đầu ra chính)
- Release Calendar & Release Plan
- Go/No-Go Checklist & Rollback Plan
- Release Notes / Changelog

---

## Sai lầm thường gặp
1. **Cho phép "nhét thêm" tính năng phút chót:** Phá vỡ Code Freeze khiến các bài test trước đó trở nên vô nghĩa.
2. **Deploy vào chiều thứ Sáu:** Nếu có sự cố vào cuối tuần, cả team không kịp trực chiến hoặc mất tinh thần.
3. **Không chuẩn bị Rollback Plan cho Database:** Code thì rollback dễ nhưng lỡ chạy script xóa cột/sửa bảng Database thì không quay lại được.
