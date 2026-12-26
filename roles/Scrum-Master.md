# Vai trò: Scrum Master (SM) / Agile Coach

## Tổng quan
**Scrum Master** là người **bảo vệ quy trình Agile/Scrum** và là **Servant Leader** (người lãnh đạo phục vụ) của team. Scrum Master **không phải là sếp** của Dev/QA, không giao việc và không đánh giá KPI cá nhân. Nhiệm vụ của SM là giúp team làm việc **mượt mà, tự chủ và ngày càng hiệu quả hơn**.

---

## Scrum Master tham gia ở giai đoạn nào?

| Giai đoạn | Việc Scrum Master làm |
|-----------|------------------------|
| Planning | Điều phối buổi Sprint Planning, giúp team ước lượng (Estimate) thực tế |
| Development | Điều phối Daily Standup, gỡ bỏ trở ngại (Impediments), bảo vệ team |
| Testing & UAT | Đảm bảo quy trình kiểm thử không bị dồn ứ vào cuối Sprint |
| Sau mỗi Sprint | Điều phối Sprint Review & Sprint Retrospective để team cải tiến liên tục |

---

## Công việc chi tiết của Scrum Master

### 1. Điều phối các buổi họp Scrum (Agile Ceremonies)
| Buổi họp | Thời lượng chuẩn (Sprint 2 tuần) | Mục tiêu & Cách SM điều phối |
|----------|----------------------------------|------------------------------|
| **Sprint Planning** | 2 – 4 giờ | Đảm bảo PO có backlog rõ ràng; team chốt **Sprint Goal** và cam kết khối lượng vừa sức. |
| **Daily Standup** | Tối đa 15 phút | Giữ đúng trọng tâm 3 câu hỏi: *Hôm qua làm gì? Hôm nay làm gì? Có kẹt gì không?* Cắt khéo các cuộc tranh luận kỹ thuật dài dòng sang họp riêng sau Daily (Parking Lot). |
| **Backlog Refinement** | 1 – 2 giờ/tuần | Giúp PO/BA làm rõ trước các Story cho Sprint tới để Planning không bị ngợp. |
| **Sprint Review (Demo)** | 1 – 2 giờ | Mời đúng stakeholders; team demo sản phẩm chạy thật (không đọc slide) và ghi nhận feedback. |
| **Sprint Retrospective** | 1 – 1.5 giờ | Tạo không gian an toàn (không đổ lỗi) để team nhìn lại và chốt **2–3 Action Items** cụ thể cho Sprint sau. |

### 2. Gỡ bỏ trở ngại (Impediment Removal)
- **Trở ngại nội bộ:** Dev và QA bất đồng về bug, môi trường Staging hay bị sập, thiếu tài khoản test.
- **Trở ngại bên ngoài:** Chờ API đối tác quá lâu, phòng ban khác chậm duyệt quyền truy cập, máy tính nhân sự mới chưa được cấp.
- SM là người chủ động đi gõ cửa các bên liên quan để giải quyết nhanh nhất, giúp Dev/QA không bị gián đoạn.

### 3. Bảo vệ team khỏi sự can thiệp bên ngoài
- Khi sếp hoặc khách hàng nhắn tin riêng nhờ Dev *"làm giúp anh cái nút này gấp lắm, 30 phút thôi"*:
  - SM đứng ra chặn lại khéo léo, hướng dẫn họ đưa yêu cầu qua **PO** để đánh giá độ ưu tiên, tránh phá vỡ kế hoạch Sprint.

### 4. Theo dõi chỉ số sức khỏe team (Agile Metrics)
- **Velocity:** Tổng Story Points hoàn thành qua từng Sprint (dùng để dự báo năng lực team, **không dùng để ép KPI**).
- **Sprint Burndown Chart:** Theo dõi lượng việc còn lại mỗi ngày. Nếu đường thực tế đi ngang nhiều ngày → cảnh báo sớm nguy cơ trễ Sprint.
- **Cycle Time:** Thời gian từ lúc 1 task bắt đầu làm (`In Progress`) đến lúc xong (`Done`).

---

## Cách phối hợp với các role khác
- **Với PO:** Giúp PO sắp xếp backlog rõ ràng, dạy PO cách viết Story đạt chuẩn INVEST.
- **Với Dev / QA:** Lắng nghe khó khăn, khuyến khích văn hóa tự chủ (Self-organizing) và hỗ trợ chéo nhau (ví dụ: Dev hỗ trợ QA test cuối Sprint để kịp Sprint Goal).
- **Với PM:** Cung cấp số liệu tiến độ Sprint để PM báo cáo tổng thể với Ban Giám Đốc/Khách hàng.

---

## Deliverables (Đầu ra chính)
- Sprint Burndown Chart / Velocity Report
- Danh sách Action Items sau mỗi buổi Retrospective (và theo dõi việc thực hiện)
- Impediment Log (Danh sách các trở ngại và trạng thái xử lý)

---

## Sai lầm thường gặp
1. **Làm "thư ký" / "sai vặt":** Chỉ lo đặt phòng họp, mua trà sữa và ghi biên bản thay vì cải thiện quy trình làm việc.
2. **Biến thành PM/Boss:** Ép tiến độ, quát mắng hoặc hỏi tội từng người trong Daily Standup.
3. **Retrospective cho có:** Họp xong ghi ra cả chục vấn đề nhưng không chốt người chịu trách nhiệm, Sprint sau mọi thứ vẫn y nguyên.
