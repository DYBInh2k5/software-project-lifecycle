# Vai trò: Project Manager (PM)

## Tổng quan
PM là người chịu trách nhiệm **toàn bộ dự án** từ lúc bắt đầu đến khi kết thúc. PM không cần tự làm mọi việc nhưng phải đảm bảo mọi việc được làm đúng, đúng hạn, trong ngân sách và đúng yêu cầu.

---

## PM tham gia ở giai đoạn nào?

| Giai đoạn | Mức độ tham gia |
|-----------|----------------|
| Sales | Hỗ trợ đánh giá tính khả thi |
| Requirement Gathering | Điều phối, kiểm soát phạm vi |
| Business Analysis | Xác nhận phạm vi, quản lý thay đổi |
| Planning | **Chủ lực** – lập toàn bộ kế hoạch |
| Contract | Xác nhận phạm vi và timeline |
| System Design | Theo dõi tiến độ thiết kế |
| Development | **Chủ lực** – theo dõi hàng ngày |
| Testing | Theo dõi bug, quyết định chuyển UAT |
| UAT | Điều phối, phân loại issue |
| Deployment | Quyết định go-live |
| Handover | Điều phối bàn giao |
| Maintenance | Quản lý quan hệ, phân loại yêu cầu |

---

## 10 nhóm quản lý của PM

### 1. Scope Management – Quản lý phạm vi

**Mục tiêu:** Đảm bảo công ty chỉ làm đúng những gì đã cam kết trong hợp đồng.

**PM phải làm:**
```
□ Xác định rõ In Scope / Out of Scope từ đầu
□ Có văn bản xác nhận phạm vi với khách hàng
□ Nhận diện ngay khi có yêu cầu ngoài phạm vi
□ Xử lý Change Request theo quy trình
□ Không để Dev làm thêm không có phê duyệt
```

**Quy trình Change Request:**
```
Khách hàng có yêu cầu mới
        ↓
BA đánh giá: có thật sự ngoài scope không?
        ↓
PM estimate thêm thời gian + chi phí
        ↓
Trình khách hàng phê duyệt
        ↓
Nếu approve → thêm vào backlog, điều chỉnh timeline
Nếu reject → ghi nhận, không làm
```

---

### 2. Schedule Management – Quản lý tiến độ

**PM phải làm:**
```
□ Lập Gantt Chart với deadline từng task
□ Theo dõi tiến độ hàng ngày
□ Phát hiện task bị chậm sớm nhất có thể
□ Điều chỉnh kế hoạch khi có thay đổi
□ Báo cáo tiến độ cho khách hàng hàng tuần
```

**Chỉ số theo dõi:**
```
- Task hoàn thành vs kế hoạch (%)
- Số task đang On Time / At Risk / Delayed
- Dự kiến ngày hoàn thành (Projected Completion Date)
- Số ngày trễ so với kế hoạch gốc
```

**Khi task bị chậm:**
```
1. Tìm nguyên nhân (blocker? thiếu thông tin? khó hơn ước lượng?)
2. Hỏi Dev cần hỗ trợ gì
3. Điều chỉnh ưu tiên
4. Nếu ảnh hưởng milestone → thông báo khách hàng sớm
5. Không giấu thông tin trễ tiến độ
```

---

### 3. Cost Management – Quản lý chi phí

**PM phải làm:**
```
□ Theo dõi chi phí thực tế vs ngân sách
□ Dự báo chi phí cuối dự án
□ Phê duyệt chi phí phát sinh
□ Báo cáo cho Ban Giám Đốc khi vượt ngân sách
```

**Công thức đơn giản:**
```
Budget Variance = Actual Cost - Planned Cost
Nếu dương: đang tiêu nhiều hơn kế hoạch → cần điều chỉnh
```

---

### 4. Resource Management – Quản lý nhân sự

**PM phải làm:**
```
□ Phân công task đúng người đúng việc
□ Đảm bảo không ai bị overload hoặc idle
□ Giải quyết conflict trong team
□ Hỗ trợ team khi gặp khó khăn
□ Xử lý khi có thành viên nghỉ đột xuất
□ Onboard thành viên mới nếu cần
```

**Dấu hiệu team đang có vấn đề:**
```
- Dev nói "gần xong" nhiều ngày liên tiếp
- Meeting hay vắng mặt không báo
- Deadline liên tục bị bỏ lỡ
- Conflict trong team không được giải quyết
- Không ai hỏi câu hỏi (có thể đang không hiểu)
```

---

### 5. Quality Management – Quản lý chất lượng

**PM phải làm:**
```
□ Đảm bảo có Definition of Done cho mọi task
□ Code review đang được thực hiện
□ QA có đủ thời gian và tài nguyên để test
□ Bug được xử lý trong SLA
□ Không skip bước nào vì áp lực deadline
```

---

### 6. Risk Management – Quản lý rủi ro

**PM phải làm:**
```
□ Lập Risk Register từ đầu dự án
□ Cập nhật Risk Register hàng tuần
□ Có phương án cho mỗi rủi ro
□ Chủ động thông báo rủi ro cho stakeholders
```

**Risk Register:**

| Rủi ro | Khả năng | Ảnh hưởng | Phương án |
|--------|----------|-----------|-----------|
| Khách hàng thay đổi yêu cầu | Cao | Cao | CR process |
| Dev key nghỉ | Trung bình | Cao | Knowledge sharing |
| API bên ngoài lỗi | Trung bình | Trung bình | Test sớm, mock API |

---

### 7. Communication Management – Quản lý giao tiếp

**PM phải làm:**
```
□ Là cầu nối duy nhất giữa team và khách hàng
□ Họp Daily Standup với team
□ Gửi Weekly Status Report cho khách hàng
□ Họp Sprint Review với khách hàng
□ Thông báo sớm khi có rủi ro hoặc thay đổi
□ Lưu trữ mọi quyết định bằng văn bản
```

**Template Weekly Status Report:**
```
Subject: [Tên dự án] – Báo cáo tiến độ tuần [X]

TÌNH TRẠNG TỔNG THỂ: 🟢 On Track / 🟡 At Risk / 🔴 Delayed

HOÀN THÀNH TUẦN NÀY:
- [X]

KẾ HOẠCH TUẦN TỚI:
- [X]

VẤN ĐỀ / RỦI RO:
- [X] – Phương án: [Y]

MILESTONE TIẾP THEO:
- [Tên milestone] – Dự kiến: [Date]
```

---

### 8. Stakeholder Management – Quản lý các bên liên quan

**PM phải xác định:**
```
Ai có ảnh hưởng đến dự án:
- Khách hàng (người ký hợp đồng)
- Người dùng cuối
- Đội phát triển
- Ban Giám Đốc
- Đối tác kỹ thuật (tích hợp bên ngoài)
```

**Nguyên tắc:**
```
- Người có influence cao + interest cao → Manage Closely
- Người có influence cao + interest thấp → Keep Satisfied
- Người có influence thấp + interest cao → Keep Informed
- Người có influence thấp + interest thấp → Monitor
```

---

### 9. Change Management – Quản lý thay đổi

**PM phải làm:**
```
□ Mọi thay đổi phạm vi phải có văn bản
□ Đánh giá impact (thời gian, chi phí, chất lượng)
□ Không để Dev tự quyết định thay đổi scope
□ Log mọi Change Request
```

---

### 10. Issue Management – Quản lý vấn đề

**PM phải làm:**
```
□ Nhận diện issue sớm (hỏi team hàng ngày)
□ Phân loại theo mức độ ảnh hưởng
□ Phân công người giải quyết
□ Track đến khi đóng
□ Escalate đúng cấp khi cần
```

---

## Một ngày làm việc điển hình của PM

```
08:30 – Đọc email, Slack, kiểm tra tiến độ trên Jira
09:00 – Daily Standup với team (15 phút)
         "Hôm qua làm gì? Hôm nay làm gì? Có blocker không?"
09:30 – Review tiến độ, cập nhật timeline
10:00 – Làm rõ yêu cầu với BA hoặc khách hàng
11:00 – Giải quyết blocker cho Dev
13:30 – Họp với khách hàng (nếu có)
14:30 – Cập nhật Issue Log, Risk Register
15:30 – Review bug list với QA
16:30 – Soạn báo cáo cuối ngày / tuần
17:00 – Lên kế hoạch ngày mai
```

---

## Tài liệu PM phụ trách

| Tài liệu | Tần suất cập nhật |
|----------|------------------|
| Project Charter | 1 lần đầu dự án |
| Project Plan | Khi có thay đổi lớn |
| Gantt Chart / Timeline | Hàng tuần |
| Risk Register | Hàng tuần |
| Issue Log | Hàng ngày |
| Change Request Log | Mỗi khi có CR |
| Weekly Status Report | Hàng tuần |
| Meeting Minutes | Sau mỗi cuộc họp |
| Project Closure Report | Cuối dự án |

---

## PM KHÔNG nên làm

```
✗ Tự quyết định kỹ thuật thay cho Tech Lead
✗ Hứa hẹn với khách hàng mà không hỏi team trước
✗ Giấu thông tin trễ tiến độ
✗ Để khách hàng và Dev giao tiếp trực tiếp không qua PM
✗ Làm thay cho team thay vì tháo gỡ blocker
✗ Bỏ qua Risk vì "chắc sẽ không xảy ra"
✗ Approve Change Request miệng mà không có văn bản
```

---

## Chứng chỉ PM phổ biến

| Chứng chỉ | Tổ chức | Phù hợp |
|-----------|---------|---------|
| PMP | PMI | Phương pháp truyền thống, quốc tế |
| PSM / CSM | Scrum.org / ScrumAlliance | Agile/Scrum |
| CAPM | PMI | Dành cho PM mới |
| Prince2 | Axelos | Phổ biến ở châu Âu |
