# Công cụ Quản lý Dự án (Project Management Tools)

Dùng bởi: **PM, BA, toàn đội**

---

## 1. Jira – Quản lý task & sprint

**Website:** https://www.atlassian.com/software/jira  
**Giá:** Miễn phí đến 10 người, từ $7.75/người/tháng  
**Dùng khi:** Dự án Agile/Scrum, cần theo dõi task, bug, sprint

### Những gì Jira làm được
```
Quản lý backlog:
  - Tạo Epic → Story → Task → Sub-task
  - Ưu tiên backlog (drag & drop)
  - Estimate story points

Sprint planning:
  - Tạo sprint, kéo task vào sprint
  - Sprint board: To Do → In Progress → Done

Theo dõi tiến độ:
  - Burndown chart (tiến độ sprint)
  - Velocity chart (năng suất từng sprint)
  - Cumulative flow diagram

Bug tracking:
  - Tạo bug report trực tiếp
  - Link bug với story gốc
  - Workflow tùy chỉnh (Open → In Progress → Fixed → Retest → Closed)

Báo cáo:
  - Sprint report
  - Release report
  - Time tracking
```

### Cách PM thiết lập Jira cho dự án mới
```
1. Tạo project → chọn Scrum hoặc Kanban
2. Tạo Components (theo module: Product, Order, Payment...)
3. Tạo Versions (Sprint 1, Sprint 2... hoặc v1.0, v1.1...)
4. Cấu hình workflow phù hợp
5. Tạo Custom Fields nếu cần (VD: "Reviewed by", "Deploy date")
6. Invite toàn đội, phân quyền
7. Cấu hình email notification
```

### Naming convention task
```
Epic: [MODULE] – Mô tả lớn
  VD: [ORDER] – Quản lý đơn hàng

Story: [Verb] [Object] as [Role]
  VD: Tạo đơn hàng mới as Nhân viên bán hàng

Task: [Action] – [Module] – [Detail]
  VD: Backend – Viết API POST /orders
      Frontend – Màn hình tạo đơn hàng
      QA – Test case module Order

Bug: [Module] – [Mô tả lỗi]
  VD: Order – Tổng tiền không cập nhật khi xóa sản phẩm
```

---

## 2. Confluence – Tài liệu dự án

**Website:** https://www.atlassian.com/software/confluence  
**Giá:** Miễn phí đến 10 người, từ $5.75/người/tháng  
**Dùng khi:** Lưu trữ tài liệu, wiki nội bộ, meeting notes

### Cấu trúc Confluence cho 1 dự án
```
Space: [Tên dự án]
├── 📋 Project Overview
│   ├── Project Charter
│   ├── Stakeholders
│   └── Timeline
├── 📝 Requirements
│   ├── BRD
│   ├── SRS
│   └── Use Cases
├── 🎨 Design
│   ├── UI/UX (link Figma)
│   ├── Architecture
│   └── Database Schema
├── 📅 Meetings
│   ├── Kickoff Meeting [Date]
│   ├── Weekly Meeting [Date]
│   └── ...
├── 🐛 QA
│   ├── Test Plan
│   └── Test Cases
└── 🚀 Deployment
    ├── Deployment Guide
    └── Go-live Checklist
```

### Tích hợp với Jira
```
- Nhúng Jira board/chart trực tiếp vào Confluence page
- Link task Jira trong tài liệu
- Meeting Minutes tự động link với Jira sprint
```

---

## 3. Trello – Kanban đơn giản

**Website:** https://trello.com  
**Giá:** Miễn phí (giới hạn), từ $5/người/tháng  
**Dùng khi:** Dự án nhỏ, không cần Scrum phức tạp, team ít người

### Cấu trúc board Trello cho dự án
```
Columns:
  📥 Backlog      → task chưa làm
  📋 To Do        → đã lên kế hoạch làm tuần này
  🔄 In Progress  → đang làm
  👀 Review       → đang review/test
  ✅ Done         → hoàn thành
  🚫 Blocked      → bị chặn, chờ
```

### Khi nào dùng Trello thay Jira
```
Dùng Trello khi:
  - Team < 5 người
  - Không cần sprint planning
  - Không cần báo cáo phức tạp
  - Khách hàng muốn đơn giản

Dùng Jira khi:
  - Team > 5 người
  - Cần Scrum/Kanban đầy đủ
  - Cần báo cáo velocity, burndown
  - Cần tích hợp với Confluence
```

---

## 4. Notion – All-in-one workspace

**Website:** https://www.notion.so  
**Giá:** Miễn phí cá nhân, $8/người/tháng (team)  
**Dùng khi:** Muốn gộp tài liệu + task + database + wiki vào 1 nơi

### Điểm mạnh của Notion so với Jira + Confluence
```
+ Giao diện đẹp, dễ dùng hơn
+ Linh hoạt hơn (trang tự thiết kế)
+ Tích hợp database, bảng, kanban, calendar trong 1 trang
+ Phù hợp dự án nhỏ muốn đơn giản
+ AI features tích hợp sẵn

- Không có Scrum features như Jira (burndown chart, velocity)
- Không scale tốt khi dự án lớn
- Tìm kiếm kém hơn Confluence
```

### Template Notion cho dự án phần mềm
```
Databases:
  - Tasks (với các property: Status, Assignee, Sprint, Priority, Module)
  - Bug Tracker (với Severity, Priority, Assigned Dev)
  - Meeting Notes (với Date, Attendees, Action Items)
  - Requirement List (với Module, Priority, Status)
```

---

## 5. Microsoft Project – Gantt Chart chuyên nghiệp

**Website:** https://project.microsoft.com  
**Giá:** Từ $10/người/tháng  
**Dùng khi:** Cần Gantt Chart chi tiết, quản lý resource, dependencies

### Khi nào cần MS Project
```
Dùng khi:
  - Dự án lớn, nhiều dependencies phức tạp
  - Cần quản lý resource allocation chi tiết
  - Khách hàng yêu cầu báo cáo Gantt chính thức
  - Cần Critical Path Analysis

Thay thế nhẹ hơn:
  - GanttProject (miễn phí, desktop)
  - TeamGantt (online)
  - Excel với template Gantt
```

---

## 6. ClickUp – Jira alternative toàn diện

**Website:** https://clickup.com  
**Giá:** Miễn phí (giới hạn), từ $7/người/tháng  
**Dùng khi:** Muốn 1 tool thay thế Jira + Confluence + Trello

### Điểm mạnh
```
+ Nhiều view: List, Board, Gantt, Calendar, Timeline
+ Có docs tích hợp (thay Confluence)
+ Time tracking tích hợp
+ Goals & OKRs tracking
+ Automation rules
+ Miễn phí nhiều tính năng hơn Jira
```

---

## So sánh nhanh

| Công cụ | Phù hợp | Giá | Độ phức tạp |
|---------|---------|-----|------------|
| Jira + Confluence | Team > 5, Scrum | Trả phí | Cao |
| Trello | Team nhỏ, đơn giản | Miễn phí/thấp | Thấp |
| Notion | Mọi quy mô, linh hoạt | Thấp | Trung bình |
| ClickUp | Muốn all-in-one | Thấp | Trung bình |
| MS Project | Dự án phức tạp, Gantt | Cao | Cao |

---

## Khuyến nghị theo quy mô

```
Startup / Team < 5 người:
  → Notion hoặc Trello
  → Miễn phí, dễ dùng

Team 5–15 người:
  → Jira (Free tier) + Confluence
  → Hoặc ClickUp

Team > 15 người:
  → Jira + Confluence (trả phí)
  → Tích hợp đầy đủ nhất
```
