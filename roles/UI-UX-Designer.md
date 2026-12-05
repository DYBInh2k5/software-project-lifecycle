# Vai trò: UI/UX Designer

## Tổng quan
**UX (User Experience)** – thiết kế trải nghiệm: luồng, logic, cách người dùng tương tác.  
**UI (User Interface)** – thiết kế giao diện: màu sắc, typography, layout, component visual.

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc làm |
|-----------|----------|
| Requirement Gathering | Làm rõ nhu cầu giao diện và trải nghiệm |
| Business Analysis | Tham khảo để hiểu luồng nghiệp vụ |
| System Design | **Chủ lực** – thiết kế toàn bộ UI/UX |
| Development | Hỗ trợ Dev triển khai đúng design |
| Testing | Kiểm tra UI có đúng design không |
| UAT | Hỗ trợ điều chỉnh UI theo feedback |

---

## Quy trình thiết kế

### Bước 1 – Research & Discovery

```
□ Đọc tài liệu BA để hiểu nghiệp vụ
□ Phỏng vấn người dùng cuối (nếu có cơ hội)
□ Nghiên cứu đối thủ cạnh tranh / benchmark
□ Hiểu thiết bị và môi trường sử dụng
  → Nhân viên dùng tablet hay desktop?
  → Ánh sáng môi trường (nhà hàng, cửa hàng...)
  → Thời gian dùng mỗi màn hình
```

### Bước 2 – Information Architecture

```
□ Sitemap: cấu trúc tổng thể các trang/màn hình
□ User Flow: đường đi của từng loại người dùng
□ Navigation structure: menu, breadcrumb
```

**Ví dụ User Flow bán hàng:**
```
Đăng nhập → Màn hình POS chờ
  → Thêm sản phẩm vào giỏ
  → Chọn khách hàng (optional)
  → Áp dụng khuyến mãi (optional)
  → Chọn phương thức thanh toán
  → Xác nhận thanh toán
  → Màn hình hóa đơn
  → In / Gửi email (optional)
  → Quay về màn hình POS chờ
```

### Bước 3 – Wireframe (Low-fidelity)

**Mục đích:** Xác định bố cục, không có màu sắc.

```
Wireframe cần thể hiện:
  - Vị trí các vùng (header, sidebar, content, footer)
  - Vị trí các element (button, form, table, card)
  - Hierarchy thông tin (cái gì quan trọng hơn)
  - Luồng điều hướng

Công cụ: Figma (pencil sketch mode), Balsamiq
```

**Lưu ý:**
```
✓ Trình bày wireframe cho PM và khách hàng trước khi thiết kế màu
✓ Xác nhận logic đúng trước khi đầu tư thời gian vào UI chi tiết
✓ Wireframe phải cover cả trạng thái empty, loading, error
```

### Bước 4 – UI Design (High-fidelity)

**Những gì cần thiết kế đủ:**

```
Màu sắc:
  - Primary color (màu chính thương hiệu)
  - Secondary color
  - Neutral colors (gray scale)
  - Semantic colors: success (#green), warning (#yellow), error (#red), info (#blue)

Typography:
  - Font family (ví dụ: Inter, Roboto)
  - Scale: H1, H2, H3, Body Large, Body, Body Small, Caption
  - Line height, letter spacing

Spacing system:
  - Base unit: 4px hoặc 8px
  - Scale: 4, 8, 12, 16, 24, 32, 48, 64...

Shadows: Mức độ elevation

Border radius: Nhất quán cho button, card, input
```

**Component library trong Figma:**
```
Buttons:
  - Variants: Primary, Secondary, Ghost, Danger
  - States: Default, Hover, Active, Disabled, Loading

Inputs:
  - States: Default, Focus, Error, Disabled, With icon

Tables:
  - Header row
  - Data row
  - Hover state
  - Selected state

Cards, Modals, Toasts, Badges, Tabs, Dropdowns...
```

**Trạng thái cần thiết kế cho mọi màn hình:**
```
1. Normal state (dữ liệu đủ)
2. Loading state (đang tải)
3. Empty state (chưa có dữ liệu)
4. Error state (lỗi tải dữ liệu)
5. No result state (tìm kiếm không có kết quả)
```

### Bước 5 – Prototype

```
□ Link các màn hình thành luồng có thể click
□ Demo các transition quan trọng
□ Trình bày với khách hàng và stakeholders
□ Thu thập feedback
□ Điều chỉnh trước khi bàn giao cho Dev
```

### Bước 6 – Design Handoff

**Bàn giao cho Dev:**

```
Trên Figma:
  □ Tất cả màn hình đã được đặt tên rõ ràng
  □ Tất cả layer có tên có nghĩa
  □ Màu sắc dùng Figma Variables/Styles
  □ Fonts dùng Text Styles
  □ Spacing chính xác
  □ Xuất asset (icon, image) đúng format và kích thước

Document:
  □ Design system guide
  □ Interaction specs (animation, timing)
  □ Responsive breakpoints
  □ Icon set
```

**Dev inspect Figma:**
```
Dev có thể xem:
  - Kích thước chính xác
  - Màu sắc (hex code)
  - Font, font-size, line-height
  - Spacing, padding
  - Export assets
```

---

## Phối hợp với Dev trong quá trình phát triển

```
□ Sẵn sàng trả lời câu hỏi từ Dev ("Màn hình này khi lỗi hiện gì?")
□ Review implementation của Dev so với design
□ Chấp nhận trade-off kỹ thuật hợp lý (không cứng nhắc)
□ Cập nhật design khi có thay đổi yêu cầu
□ Không thay đổi design lúc Dev đang code (gây lãng phí)
```

---

## Design Review Checklist

```
Trước khi gửi Dev:
□ Tất cả màn hình đã có
□ Tất cả trạng thái đã có (loading, empty, error)
□ Responsive đã thiết kế
□ Khách hàng đã approve
□ Không còn câu hỏi nào từ BA chưa được trả lời trong design
□ Naming convention nhất quán
□ Component library đủ
```

---

## Công cụ

| Công cụ | Mục đích |
|---------|----------|
| Figma | Wireframe, UI design, prototype, handoff |
| FigJam | Brainstorm, user flow |
| Maze / UserTesting | Usability testing |
| Zeplin | Handoff (thay thế Figma Inspect) |
| Adobe Illustrator | Vector asset phức tạp |
| Lottie / Rive | Animation |

---

## Những lỗi thường gặp

```
✗ Thiết kế chỉ happy path, quên trạng thái empty/error/loading
✗ Dùng màu tùy tiện không từ design system
✗ Không thiết kế responsive
✗ Bàn giao Figma messy (layer không tên, font không dùng style)
✗ Thay đổi design khi Dev đang code không thông báo
✗ Không lắng nghe feedback kỹ thuật từ Dev ("không làm được")
✗ Typography không có hệ thống, mỗi màn hình font khác nhau
```
