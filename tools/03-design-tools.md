# Công cụ Thiết kế (Design Tools)

Dùng bởi: **UI/UX Designer, BA, PM, Developer**

---

## 1. Figma – UI/UX Design (tiêu chuẩn ngành)

**Website:** https://figma.com  
**Giá:** Miễn phí (3 project), từ $12/người/tháng  
**Dùng khi:** Wireframe, UI design, prototype, design handoff

### Tại sao Figma là lựa chọn số 1
```
+ Chạy trên browser, không cần cài đặt
+ Cộng tác real-time (nhiều người cùng edit)
+ Dev inspect trực tiếp trên Figma (không cần Zeplin)
+ Component & Design System mạnh
+ Auto Layout cho responsive design
+ Prototype có thể click được
+ Plugin ecosystem phong phú
+ Free tier đủ dùng cho team nhỏ
```

### Cấu trúc file Figma chuẩn cho dự án
```
File: [Tên Dự Án] – Design

Pages:
  📐 Cover         → Thông tin dự án, version history
  🎨 Design System → Color, Typography, Components
  📊 Wireframes    → Low-fidelity layouts
  🖥️ Desktop UI   → Các màn hình desktop chi tiết
  📱 Mobile UI    → Các màn hình mobile (nếu có)
  🔄 Flows        → User flows, prototypes
  🗑️ Archive      → Màn hình cũ, không dùng nữa
```

### Figma cho Developer
```
Dev làm gì với Figma:
  - Inspect panel: xem kích thước, màu sắc, spacing
  - Export assets: icon (SVG), ảnh (PNG/WebP)
  - Copy CSS: màu, font, border-radius
  - Xem component variants
  - Comment trực tiếp lên design

Dev KHÔNG được:
  - Chỉnh sửa design trực tiếp
  - Tự ý thay đổi màu/font khi code (hỏi designer)
```

### Plugin Figma hữu ích
```
Unsplash       → Insert ảnh miễn phí ngay trong Figma
Iconify        → 100k+ icons
Lorem ipsum    → Fake text nhanh
Stark          → Kiểm tra color contrast (accessibility)
FigJam         → Whiteboard, brainstorm
Tokens Studio  → Quản lý design tokens
Figma to Code  → Export sang React/HTML (tham khảo)
```

---

## 2. FigJam – Whiteboard & Brainstorm

**Website:** https://figma.com/figjam  
**Giá:** Miễn phí, bundled với Figma  
**Dùng khi:** Brainstorm, vẽ user flow, sơ đồ nghiệp vụ, retro

### Dùng FigJam trong dự án
```
Requirement Gathering:
  → Vẽ sơ đồ quy trình nghiệp vụ cùng khách hàng
  → Mapping user journey

Planning:
  → Brainstorm features
  → Affinity mapping
  → Sprint retrospective

Architecture:
  → Vẽ system architecture phác thảo nhanh
  → Data flow diagram
```

---

## 3. draw.io / diagrams.net – Sơ đồ kỹ thuật

**Website:** https://app.diagrams.net  
**Giá:** Hoàn toàn miễn phí  
**Dùng khi:** ERD, Flowchart, Sequence Diagram, Architecture Diagram

### Các loại sơ đồ cần vẽ trong dự án

**BA dùng:**
```
Flowchart / Activity Diagram:
  → Vẽ luồng nghiệp vụ

Use Case Diagram:
  → Actors và relationships

Swimlane Diagram:
  → Phân trách nhiệm trong quy trình
```

**Tech Lead dùng:**
```
System Architecture:
  → Tổng quan components và kết nối

Sequence Diagram:
  → Thứ tự gọi giữa services/components

ERD (Entity Relationship Diagram):
  → Cấu trúc database

Deployment Diagram:
  → Hạ tầng server
```

### Lưu trữ sơ đồ
```
Lưu file .drawio vào:
  - Confluence page (embed trực tiếp)
  - GitHub repository (file .drawio + export PNG)
  - Google Drive / SharePoint
```

---

## 4. Miro – Whiteboard cộng tác online

**Website:** https://miro.com  
**Giá:** Miễn phí (3 board), từ $8/người/tháng  
**Dùng khi:** Workshop từ xa, sprint planning, retrospective

### Miro vs FigJam
| Tiêu chí | Miro | FigJam |
|----------|------|--------|
| Template | Nhiều hơn | Ít hơn |
| Tích hợp Jira | ✓ | ✗ |
| Tích hợp Figma | ✓ | Native |
| Giá | Cao hơn | Rẻ hơn |
| Phù hợp | Team lớn, nhiều workshop | Team Figma |

---

## 5. Zeplin – Design Handoff (thay thế Figma Inspect)

**Website:** https://zeplin.io  
**Giá:** Miễn phí 1 project, từ $6/người/tháng  
**Dùng khi:** Muốn platform handoff chuyên dụng hơn Figma Inspect

> Hiện tại Figma Inspect đã khá tốt → chỉ dùng Zeplin nếu có lý do đặc biệt.

---

## Quy trình Design → Dev Handoff chuẩn

```
Designer:
  1. Hoàn thành design trên Figma
  2. Tổ chức layer, đặt tên rõ ràng
  3. Export assets (icon SVG, ảnh)
  4. Tạo component library
  5. Thông báo Dev: "Design cho [màn hình] đã sẵn sàng"

Developer:
  1. Mở Figma, vào Inspect mode
  2. Xem kích thước, spacing, màu sắc
  3. Export assets cần thiết
  4. Comment vào Figma nếu có câu hỏi

Không làm:
  ✗ Dev tự đoán màu sắc, kích thước
  ✗ Designer thay đổi design khi Dev đang code không báo
  ✗ Bàn giao Figma file chưa được organize
```
