# Công cụ Phân tích Nghiệp vụ (BA & Analysis Tools)

Dùng bởi: **BA, PM**

---

## 1. draw.io / diagrams.net – Vẽ sơ đồ miễn phí tốt nhất

**Website:** https://app.diagrams.net  
**Giá:** Hoàn toàn miễn phí  
**Lưu trữ:** Google Drive, GitHub, OneDrive, local

### Các sơ đồ BA thường vẽ

**Flowchart – Luồng quy trình:**
```
Dùng khi: Mô tả quy trình từng bước
Ví dụ: Quy trình tạo đơn hàng → thanh toán → trừ kho

Ký hiệu:
  ○ → Bắt đầu / Kết thúc
  □ → Hành động / Bước xử lý
  ◇ → Điều kiện (Decision)
  → → Luồng
```

**Swimlane Diagram – Phân trách nhiệm:**
```
Dùng khi: Nhiều người/hệ thống cùng tham gia quy trình
Ví dụ: Luồng mua hàng: Khách hàng | Nhân viên | Hệ thống | Kho

Mỗi "làn" (lane) = 1 actor
Action nằm trong lane = do actor đó thực hiện
```

**Use Case Diagram:**
```
Dùng khi: Tổng quan hệ thống, ai làm gì
Components:
  Actor = người dùng (hình người)
  Use Case = chức năng (hình oval)
  <<include>> = chức năng bắt buộc dùng
  <<extend>> = chức năng tùy chọn mở rộng
```

**ERD – Entity Relationship Diagram:**
```
Dùng khi: Mô tả cấu trúc dữ liệu
Thay thế: dbdiagram.io (đẹp hơn, code-based)
```

**Sequence Diagram:**
```
Dùng khi: Mô tả thứ tự tương tác giữa hệ thống
Ví dụ: Frontend → Backend → Database → External API
```

### Lưu sơ đồ draw.io vào đâu
```
Option 1: Google Drive
  → Mở app.diagrams.net → chọn Google Drive
  → Share link cho cả team

Option 2: Confluence
  → Plugin draw.io for Confluence (embed trực tiếp)
  → Chỉnh sửa trong Confluence luôn

Option 3: GitHub
  → Lưu file .drawio vào repo
  → Export PNG để xem preview trong README
```

---

## 2. Miro – Brainstorm & Workshop online

**Website:** https://miro.com  
**Giá:** Miễn phí 3 board, từ $8/người/tháng

### Miro dùng trong dự án phần mềm

**Discovery Workshop (cùng khách hàng):**
```
1. Vẽ "As-Is" quy trình hiện tại của khách hàng
2. Xác định pain points (sticky notes màu đỏ)
3. Brainstorm giải pháp
4. Vẽ "To-Be" quy trình mong muốn
5. Prioritize features (voting)
```

**Story Mapping:**
```
Horizontal: User journey (các bước người dùng thực hiện)
Vertical: Stories dưới mỗi bước (từ must-have đến nice-to-have)

Ví dụ:
  Login | Browse Products | Add to Cart | Checkout | Track Order
   ↓           ↓               ↓            ↓           ↓
  [stories]  [stories]      [stories]   [stories]  [stories]
```

**Sprint Retrospective:**
```
4 cột:
  😊 What went well (tiếp tục làm)
  😞 What didn't go well (cần cải thiện)
  💡 What to try (thử cái mới)
  ❓ Questions (cần làm rõ)
```

---

## 3. Lucidchart – Sơ đồ chuyên nghiệp hơn draw.io

**Website:** https://lucidchart.com  
**Giá:** Miễn phí (3 document), từ $7.95/tháng  
**Dùng khi:** Muốn sơ đồ đẹp hơn draw.io, tích hợp Confluence/Jira

---

## 4. Balsamiq – Wireframe chuyên dụng

**Website:** https://balsamiq.com  
**Giá:** Từ $9/tháng  
**Dùng khi:** BA muốn tự vẽ wireframe sơ bộ trước khi Designer làm

### Đặc điểm Balsamiq
```
+ Style "hand-drawn" → khách hàng hiểu đây là phác thảo, không phải final
+ Thư viện component UI sẵn có (button, form, table...)
+ Nhanh hơn Figma cho wireframe sơ bộ
- Không phù hợp cho high-fidelity design
```

---

## 5. Optimal Workshop – User Research

**Website:** https://www.optimalworkshop.com  
**Giá:** Miễn phí (giới hạn), từ $99/tháng  
**Dùng khi:** Nghiên cứu người dùng, kiểm tra navigation, card sorting

### Các tool trong Optimal Workshop
```
Treejack: Test information architecture
  → Người dùng có tìm thấy chức năng X không?

OptimalSort: Card sorting
  → Người dùng sắp xếp chức năng thế nào?

Chalkmark: First click test
  → Người dùng click vào đâu đầu tiên?

Reframer: Note-taking khi phỏng vấn
```

---

## 6. Hotjar – Phân tích hành vi người dùng thực tế

**Website:** https://hotjar.com  
**Giá:** Miễn phí (giới hạn), từ $32/tháng  
**Dùng khi:** Sau go-live, muốn hiểu người dùng thực tế dùng hệ thống như thế nào

### Những gì Hotjar cung cấp
```
Heatmaps:
  → Người dùng click vào đâu nhiều nhất?
  → Người dùng scroll đến đâu?
  → Phần nào được chú ý nhất?

Session Recordings:
  → Xem video lại cách người dùng dùng hệ thống
  → Tìm điểm người dùng bị "stuck"

Feedback:
  → Nút "Góp ý" ngay trên trang
  → Người dùng rate và comment
```

---

## 7. Confluence – Wiki & Tài liệu

Xem chi tiết ở file `01-project-management-tools.md`.

**Template Confluence hữu ích cho BA:**
```
Meeting Notes template:
  - Date, Attendees
  - Agenda
  - Discussion points
  - Decisions made
  - Action items (Người | Việc | Deadline)
  - Next meeting

Requirements template:
  - Requirement ID
  - Description
  - Priority (Must/Should/Nice)
  - Acceptance Criteria
  - Status

Decision Log:
  - Quyết định gì
  - Tại sao
  - Ai quyết định
  - Ngày
  - Hậu quả nếu đổi ý
```

---

## Tổng hợp – BA dùng công cụ nào khi nào

| Việc cần làm | Công cụ |
|-------------|---------|
| Vẽ flowchart, swimlane | draw.io |
| Workshop cùng khách hàng | Miro / FigJam |
| Viết tài liệu BRD, SRS | Confluence / Notion / Word |
| User Story mapping | Miro |
| Wireframe sơ bộ | Balsamiq / Figma (Wireframe mode) |
| ERD database | dbdiagram.io / draw.io |
| Sequence diagram | draw.io / PlantUML |
| Retrospective | Miro |
| Quản lý yêu cầu | Jira + Confluence |
