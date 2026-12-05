# Giai đoạn 4 – Lập kế hoạch dự án (Project Planning)

## Mục tiêu
Xác định rõ ai làm gì, trong bao lâu, tốn bao nhiêu, có những rủi ro gì – và tạo ra kế hoạch để kiểm soát toàn bộ dự án.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| PM | Dẫn dắt, lập toàn bộ kế hoạch |
| Technical Lead | Ước lượng thời gian kỹ thuật |
| BA | Xác nhận phạm vi và yêu cầu |
| DevOps | Lên kế hoạch hạ tầng |
| QA Lead | Lên kế hoạch kiểm thử |

---

## Quy trình chi tiết

### Bước 1 – Lập Work Breakdown Structure (WBS)

**PM phân rã dự án thành các công việc nhỏ:**

```
Dự án
├── 1. Khởi động (Initiation)
│   ├── 1.1 Kick-off meeting
│   └── 1.2 Project Charter
├── 2. Phân tích (Analysis)
│   ├── 2.1 Requirement Gathering
│   ├── 2.2 Business Analysis
│   └── 2.3 SRS
├── 3. Thiết kế (Design)
│   ├── 3.1 UI/UX Design
│   │   ├── 3.1.1 Wireframe
│   │   └── 3.1.2 UI Design
│   └── 3.2 System Design
│       ├── 3.2.1 Architecture
│       ├── 3.2.2 Database Design
│       └── 3.2.3 API Design
├── 4. Phát triển (Development)
│   ├── 4.1 Module Product
│   ├── 4.2 Module Inventory
│   ├── 4.3 Module Order
│   ├── 4.4 Module Payment
│   ├── 4.5 Module Promotion
│   ├── 4.6 Module Return
│   ├── 4.7 Module E-Invoice
│   ├── 4.8 Module Report
│   └── 4.9 Module User & Permission
├── 5. Kiểm thử (Testing)
│   ├── 5.1 Functional Testing
│   ├── 5.2 Integration Testing
│   └── 5.3 Performance Testing
├── 6. UAT
├── 7. Triển khai (Deployment)
└── 8. Bàn giao (Handover)
```

---

### Bước 2 – Ước lượng thời gian

**PM + Technical Lead ước lượng mỗi công việc:**

**Các kỹ thuật ước lượng:**

| Kỹ thuật | Cách làm |
|----------|----------|
| Expert Judgment | Người có kinh nghiệm đưa ra con số |
| Planning Poker | Cả nhóm ước lượng bằng thẻ, thống nhất |
| Three-Point Estimation | (Optimistic + 4×Most Likely + Pessimistic) ÷ 6 |
| Story Points | Ước lượng độ phức tạp tương đối (Agile) |

**Ví dụ ước lượng theo module (giả định):**

| Module | Backend (ngày) | Frontend (ngày) | QA (ngày) |
|--------|---------------|-----------------|-----------|
| Product | 5 | 4 | 3 |
| Inventory | 7 | 5 | 4 |
| Order | 8 | 6 | 5 |
| Payment | 5 | 3 | 3 |
| Promotion | 6 | 4 | 4 |
| Return | 4 | 3 | 3 |
| E-Invoice | 6 | 3 | 3 |
| Report | 5 | 5 | 3 |
| User/Permission | 4 | 3 | 2 |
| **Tổng** | **50** | **36** | **30** |

> Thêm 20–30% buffer cho rủi ro và làm lại.

---

### Bước 3 – Lập lịch dự án (Project Schedule)

**PM tạo Gantt Chart:**

```
Tuần 1–2:   Requirement Gathering
Tuần 3–4:   Business Analysis + SRS
Tuần 5–7:   UI/UX Design + System Design (song song)
Tuần 8–15:  Development (theo sprint 2 tuần)
Tuần 14–17: Testing (overlap với dev cuối)
Tuần 18–19: UAT
Tuần 20:    Deployment + Go-live
Tuần 21:    Handover + Training
```

**Xác định Milestones:**

| Milestone | Mô tả | Deadline dự kiến |
|-----------|-------|-----------------|
| M1 | SRS được approve | Cuối tuần 4 |
| M2 | UI/UX được approve | Cuối tuần 7 |
| M3 | Dev hoàn thành 50% | Cuối tuần 11 |
| M4 | Dev hoàn thành 100% | Cuối tuần 15 |
| M5 | Testing pass | Cuối tuần 17 |
| M6 | UAT sign-off | Cuối tuần 19 |
| M7 | Go-live | Tuần 20 |
| M8 | Handover hoàn thành | Tuần 21 |

---

### Bước 4 – Lập kế hoạch nhân sự (Resource Plan)

**PM xác định:**
- Cần bao nhiêu người?
- Mỗi người tham gia ở giai đoạn nào?
- Làm full-time hay part-time?
- Ai là người dự phòng?

**Ví dụ:**

| Vai trò | Số lượng | Giai đoạn | % thời gian |
|---------|----------|-----------|------------|
| PM | 1 | Toàn bộ | 100% |
| BA | 1 | Giai đoạn 2–3, 9 | 100% |
| UI/UX | 1 | Giai đoạn 6 | 100% |
| Tech Lead | 1 | Giai đoạn 6–8 | 100% |
| Backend Dev | 2 | Giai đoạn 7 | 100% |
| Frontend Dev | 1 | Giai đoạn 7 | 100% |
| QA | 1 | Giai đoạn 8–9 | 100% |
| DevOps | 1 | Giai đoạn 10 | 50% |

---

### Bước 5 – Lập ngân sách (Budget Plan)

**PM tính toán chi phí:**

```
Chi phí nhân sự = Số ngày × Mức lương ngày

Ví dụ:
  PM (21 tuần × 5 ngày × 1.5tr/ngày) = 157.5 triệu
  BA (8 tuần × 5 ngày × 1.2tr/ngày) = 48 triệu
  Tech Lead (12 tuần × 5 ngày × 1.8tr/ngày) = 108 triệu
  Backend Dev x2 (8 tuần × 5 ngày × 1.2tr/ngày × 2) = 96 triệu
  Frontend Dev (8 tuần × 5 ngày × 1.0tr/ngày) = 40 triệu
  QA (6 tuần × 5 ngày × 0.8tr/ngày) = 24 triệu
  UI/UX (3 tuần × 5 ngày × 1.0tr/ngày) = 15 triệu
  DevOps (2 tuần × 5 ngày × 1.2tr/ngày) = 12 triệu
  Hạ tầng server = 15 triệu
  Phần mềm, tools = 5 triệu
  Chi phí dự phòng (10%) = ~52 triệu
  ------------------------------------------
  Tổng ước tính ≈ 572 triệu
```

> Đây là con số minh họa. Chi phí thực tế phụ thuộc quy mô dự án và mức lương thị trường.

---

### Bước 6 – Lập kế hoạch quản lý rủi ro (Risk Register)

**PM xác định và đánh giá rủi ro:**

| ID | Rủi ro | Khả năng xảy ra | Mức độ ảnh hưởng | Risk Score | Phương án ứng phó |
|----|--------|-----------------|-----------------|------------|-------------------|
| R01 | Khách hàng thay đổi yêu cầu liên tục | Cao | Cao | 9/9 | Change Request process, freeze requirements sau BA |
| R02 | Dev key nghỉ việc giữa chừng | Trung bình | Cao | 6/9 | Knowledge sharing, tài liệu hóa code |
| R03 | API bên thứ 3 không ổn định | Trung bình | Trung bình | 4/9 | Test API sớm, có mock API backup |
| R04 | Khách hàng phản hồi chậm | Cao | Trung bình | 6/9 | SLA phản hồi trong hợp đồng |
| R05 | Hiểu sai yêu cầu | Trung bình | Cao | 6/9 | Sign-off tài liệu BA, demo sớm |
| R06 | QA phát hiện nhiều lỗi trước UAT | Trung bình | Trung bình | 4/9 | Code review chặt, unit test |
| R07 | Server gặp sự cố khi go-live | Thấp | Cao | 3/9 | Staging test, backup plan |

**Risk Score = Khả năng (1–3) × Ảnh hưởng (1–3)**

---

### Bước 7 – Lập kế hoạch giao tiếp (Communication Plan)

**PM xác định:**

| Giao tiếp | Nội dung | Tần suất | Người tham gia | Kênh |
|-----------|----------|----------|----------------|------|
| Daily Standup | Tiến độ, blocker | Hàng ngày | Dev, QA, BA, PM | Zoom / Teams |
| Weekly Report | Tiến độ tổng thể | Hàng tuần | PM → khách hàng | Email |
| Sprint Review | Demo tính năng | 2 tuần/lần | Toàn đội + khách hàng | Zoom |
| Issue Meeting | Giải quyết vấn đề phát sinh | Khi cần | Liên quan | Zoom |
| Monthly Summary | Tổng kết tháng | Hàng tháng | PM + khách hàng | Email + Zoom |

---

### Bước 8 – Lập kế hoạch chất lượng (Quality Plan)

**PM + QA Lead:**

```
Definition of Done (DoD) cho mỗi task:
  □ Code đã được review bởi ít nhất 1 người
  □ Unit test đã viết và pass
  □ Không có lỗi build
  □ Đã merge vào nhánh develop
  □ QA đã test và xác nhận

Definition of Ready (DoR) cho mỗi User Story:
  □ Có acceptance criteria rõ ràng
  □ Design đã được approve
  □ Dependencies đã được xác định
  □ Đã ước lượng
```

---

## Tài liệu đầu ra

| Tài liệu | Nội dung |
|----------|----------|
| Project Charter | Tổng quan dự án, mục tiêu, phạm vi, stakeholders |
| Project Management Plan | Kế hoạch tổng thể |
| WBS | Phân rã công việc |
| Project Schedule / Gantt Chart | Lịch chi tiết |
| Resource Plan | Kế hoạch nhân sự |
| Budget Plan | Ngân sách |
| Risk Register | Danh sách rủi ro |
| Communication Plan | Kế hoạch giao tiếp |
| Quality Management Plan | Kế hoạch chất lượng |
| Milestone Plan | Các cột mốc quan trọng |

---

## Checklist PM trước khi kết thúc giai đoạn

```
□ WBS đã phân rã đủ chi tiết để ước lượng
□ Tất cả task đã có người phụ trách
□ Timeline đã được team xác nhận là khả thi
□ Rủi ro chính đã được xác định và có phương án
□ Ngân sách đã được phê duyệt
□ Kế hoạch giao tiếp đã thống nhất với khách hàng
□ Khách hàng đã sign-off Project Charter
```
