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
- **Product Vision:** Trả lời 4 câu hỏi cốt lõi:
  - Sản phẩm này dành cho ai (Target Users)?
  - Giải quyết nỗi đau gì lớn nhất của họ?
  - Điểm khác biệt so với đối thủ là gì?
  - Công ty kiếm tiền / tạo giá trị từ đâu (Business Model)?
- **Product Roadmap (theo Quý/Tháng):** Chia theo **Outcome (Kết quả mong muốn)** thay vì chỉ liệt kê tính năng. Ví dụ: *Q1: Tăng tỷ lệ đăng ký thành công từ 40% lên 65%*.

### 2. Quản lý & Ưu tiên Product Backlog
**Product Backlog** là danh sách duy nhất chứa mọi thứ cần làm (tính năng mới, cải tiến, sửa bug, technical debt).

**3 framework ưu tiên thực chiến:**
```
1. MoSCoW (Nhanh, dễ dùng khi chốt scope MVP):
   - Must have: Không có thì sản phẩm không chạy được
   - Should have: Quan trọng nhưng có thể lùi sang bản sau nếu thiếu thời gian
   - Could have: Có thì tốt, không có không sao
   - Won't have (this time): Chắc chắn chưa làm đợt này

2. RICE Score (Dùng khi có nhiều ý tưởng ngang nhau):
   RICE = (Reach × Impact × Confidence) / Effort
   - Reach: Bao nhiêu user bị ảnh hưởng trong 1 tháng?
   - Impact: Tác động mạnh cỡ nào? (3 = Rất lớn, 2 = Cao, 1 = Trung bình, 0.5 = Thấp)
   - Confidence: Độ tự tin vào số liệu (%)
   - Effort: Tốn bao nhiêu Man-month để làm?

3. Ma trận Value vs Effort:
   - Value Cao + Effort Thấp  → LÀM NGAY (Quick Wins)
   - Value Cao + Effort Cao   → Lên kế hoạch chia nhỏ (Major Projects)
   - Value Thấp + Effort Thấp → Làm khi rảnh (Fill-ins)
   - Value Thấp + Effort Cao  → BỎ QUA (Time Sinks)
```

### 3. Viết & Làm rõ User Story (Backlog Refinement)
- Phối hợp với BA viết User Story theo chuẩn:
  > *Là [vai trò người dùng], tôi muốn [làm gì], để [đạt được giá trị gì].*
- Đảm bảo mọi story trước khi vào Sprint đều đạt tiêu chí **INVEST**:
  - **I**ndependent (Độc lập, ít phụ thuộc chéo)
  - **N**egotiable (Có thể thương lượng cách làm)
  - **V**aluable (Mang lại giá trị rõ ràng cho user/business)
  - **E**stimable (Dev ước lượng được công sức)
  - **S**mall (Đủ nhỏ để hoàn thành trong 1 Sprint)
  - **T**estable (QA có thể viết test case kiểm chứng được)

### 4. Nghiệm thu sản phẩm (Sprint Review / UAT)
- Kiểm tra tính năng Dev đã làm dựa trên **Acceptance Criteria (AC)** và **Definition of Done (DoD)**.
- Có quyền **Accept** (chấp nhận đưa lên Production) hoặc **Reject** (trả lại để sửa nếu chưa đạt).

### 5. Đo lường & Ra quyết định dựa trên dữ liệu (Data-driven)
- **Chỉ số cần theo dõi hàng tuần:**
  - **DAU / MAU:** Số người dùng hoạt động hàng ngày / hàng tháng.
  - **Activation Rate:** Tỷ lệ user mới thực hiện hành động cốt lõi lần đầu (vd: tạo đơn đầu tiên).
  - **Retention Rate (D1, D7, D30):** Tỷ lệ user quay lại sau 1, 7, 30 ngày.
  - **Conversion Rate:** Tỷ lệ chuyển đổi từ xem sang mua/đăng ký.
  - **Churn Rate:** Tỷ lệ người dùng rời bỏ / hủy gói trả phí.

---

## Cách PO phối hợp với các role khác
- **Với PM:** PO giữ *Scope & Priority*, PM giữ *Timeline, Budget & Resource*. Khi thiếu thời gian, PM báo nguy cơ trễ, PO quyết định cắt bớt tính năng nào để kịp ngày ra mắt.
- **Với BA:** PO đưa định hướng & ưu tiên; BA đào sâu chi tiết từng luồng nghiệp vụ, edge case và viết SRS/User Story.
- **Với Tech Lead / Dev:** PO giải thích *Bài toán & Lý do (Why/What)*; Tech Lead/Dev quyết định *Giải pháp kỹ thuật (How)*.

---

## Deliverables (Đầu ra chính)
- Product Vision & Strategy
- Product Roadmap
- Product Backlog (đã được ưu tiên rõ ràng)
- Release Plan & Release Notes (phối hợp với PM/Tech Lead)

---

## Sai lầm thường gặp
1. **Nhận hết mọi yêu cầu ("Yes-man"):** Không dám từ chối khiến backlog phình to, sản phẩm rối rắm, mất trọng tâm.
2. **Viết sẵn giải pháp kỹ thuật:** Ép Dev phải dùng công nghệ X hoặc thiết kế bảng Y thay vì nêu vấn đề cần giải quyết.
3. **Thay đổi ưu tiên giữa Sprint:** Làm team mất tập trung, mất động lực và giảm tốc độ (velocity).
4. **Ra mắt xong là bỏ mặc:** Không đo lường xem tính năng mới có thực sự được user dùng hay không.
