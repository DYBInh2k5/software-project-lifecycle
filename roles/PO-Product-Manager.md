# Vai trò: Product Owner (PO) / Product Manager

## Tổng quan
**Product Owner (PO)** / **Product Manager** là người đại diện cho **khách hàng, người dùng cuối và mục tiêu kinh doanh**. Nếu PM (Project Manager) trả lời câu hỏi *"Làm thế nào để dự án xong đúng hạn, đúng ngân sách?"*, thì PO trả lời câu hỏi **"Làm cái gì, tại sao phải làm, và làm cái nào trước?"**.

---

## PO tham gia ở giai đoạn nào?

| Giai đoạn | Việc PO làm |
|-----------|-------------|
| Sales / Khởi tạo | Định hình Product Vision, xác định giá trị cốt lõi (Value Proposition) |
| Requirement Gathering | Làm việc với Stakeholders để hiểu nỗi đau (Pain points) và mục tiêu kinh doanh |
| Business Analysis | Phối hợp với BA để chuyển hóa nhu cầu thành **Product Backlog** |
| Planning | **Chủ lực** – sắp xếp thứ tự ưu tiên (Prioritization) cho từng Sprint/Release |
| System Design | Đảm bảo giải pháp kỹ thuật đáp ứng đúng trải nghiệm và mục tiêu sản phẩm |
| Development | Trả lời nhanh các câu hỏi về nghiệp vụ/ưu tiên, tham gia Sprint Review |
| Testing & UAT | **Chủ lực** – nghiệm thu tính năng theo Definition of Done (DoD) |
| Deployment | Quyết định thời điểm Go-live / Release dựa trên mức độ sẵn sàng của sản phẩm |
| Maintenance | Thu thập feedback người dùng thật, phân tích dữ liệu (Analytics) để cải tiến |

---

## Công việc chi tiết của PO

### 1. Xây dựng Product Vision & Roadmap
- Xác định **Product Vision**: Sản phẩm giải quyết vấn đề gì, cho ai, khác biệt gì so với đối thủ?
- Lập **Product Roadmap** (theo quý/tháng): Các cột mốc tính năng lớn (Epics/Themes) gắn với mục tiêu kinh doanh (OKRs/KPIs).

### 2. Quản lý & Ưu tiên Product Backlog
- **Product Backlog** là danh sách duy nhất chứa mọi thứ cần làm (tính năng mới, cải tiến, sửa bug, technical debt).
- **Kỹ thuật sắp xếp ưu tiên phổ biến:**
  - **MoSCoW:** Must have, Should have, Could have, Won't have.
  - **RICE:** Reach (độ phủ) × Impact (tác động) × Confidence (độ tự tin) / Effort (công sức).
  - **Value vs Effort:** Làm trước những việc *Giá trị cao – Công sức thấp* (Quick wins).

### 3. Viết & Làm rõ User Story (Backlog Refinement)
- Phối hợp với BA viết User Story theo chuẩn:
  `Là [vai trò người dùng], tôi muốn [làm gì], để [đạt được giá trị gì].`
- Đảm bảo mọi story trước khi vào Sprint đều đạt **INVEST** (Independent, Negotiable, Valuable, Estimable, Small, Testable).

### 4. Nghiệm thu sản phẩm (Sprint Review / UAT)
- Kiểm tra tính năng Dev đã làm dựa trên **Acceptance Criteria (AC)** và **Definition of Done (DoD)**.
- Có quyền **Accept** (chấp nhận đưa lên Production) hoặc **Reject** (trả lại để sửa nếu chưa đạt).

### 5. Đo lường & Ra quyết định dựa trên dữ liệu (Data-driven)
- Theo dõi các chỉ số sản phẩm: **DAU/MAU** (người dùng hoạt động), **Retention** (tỷ lệ giữ chân), **Conversion Rate** (tỷ lệ chuyển đổi), **Churn Rate** (tỷ lệ rời bỏ).
- Chạy A/B Testing để kiểm chứng giả thuyết trước khi đầu tư lớn.

---

## Deliverables (Đầu ra chính)
- Product Vision & Strategy
- Product Roadmap
- Product Backlog (đã được ưu tiên rõ ràng)
- Release Plan & Release Notes (phối hợp với PM/Tech Lead)

---

## Kỹ năng cần thiết
- **Tư duy sản phẩm & Kinh doanh:** Hiểu thị trường, mô hình kinh doanh, tâm lý người dùng.
- **Kỹ năng giao tiếp & Thuyết phục:** Nói "KHÔNG" khéo léo với các yêu cầu ngoài lề từ sếp hoặc khách hàng.
- **Phân tích dữ liệu:** Đọc hiểu Google Analytics, Mixpanel, SQL cơ bản để tự kiểm tra số liệu.

---

## Sai lầm thường gặp
1. **Nhận hết mọi yêu cầu:** Không dám từ chối khiến backlog phình to, sản phẩm rối rắm.
2. **Đẩy việc viết chi tiết cho Dev tự đoán:** Không có Acceptance Criteria rõ ràng.
3. **Thay đổi ưu tiên giữa Sprint:** Làm team mất tập trung và giảm năng suất.
