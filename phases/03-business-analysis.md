# Giai đoạn 3 – Phân tích nghiệp vụ & Phạm vi (Business Analysis & Scope)

## Mục tiêu
Chuyển yêu cầu thô từ khách hàng thành tài liệu kỹ thuật đủ chi tiết để Dev có thể xây dựng và QA có thể kiểm thử. Đồng thời xác định rõ phạm vi dự án.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| BA | Phân tích, viết tài liệu, vẽ sơ đồ |
| PM | Xác nhận phạm vi, kiểm soát scope creep |
| Technical Lead | Review tính khả thi kỹ thuật |
| Customer | Xác nhận tài liệu phân tích |

---

## Quy trình chi tiết

### Bước 1 – Phân tích cấu trúc hệ thống

**BA xác định:**
- Hệ thống chia thành bao nhiêu module?
- Mỗi module gồm những chức năng gì?
- Các module liên kết với nhau thế nào?

**Ví dụ cấu trúc module hệ thống POS:**

```
Hệ thống Quản lý Bán Hàng
├── Product Management
│   ├── Quản lý sản phẩm
│   ├── Quản lý danh mục
│   └── Quản lý nhãn hiệu
├── Inventory Management
│   ├── Nhập kho
│   ├── Xuất kho
│   ├── Chuyển kho
│   └── Kiểm kê
├── Order Management
│   ├── Tạo đơn hàng
│   ├── Xem danh sách đơn
│   ├── Hủy đơn hàng
│   └── Lịch sử đơn hàng
├── Payment Management
│   ├── Thanh toán tiền mặt
│   ├── Thanh toán chuyển khoản
│   └── Thanh toán thẻ
├── Promotion Management
│   ├── Chương trình khuyến mãi
│   └── Voucher
├── Return Management
│   └── Trả hàng
├── Customer Management
│   └── Quản lý khách hàng
├── E-Invoice
│   └── Tích hợp MISA
├── Report
│   ├── Báo cáo doanh thu
│   └── Báo cáo tồn kho
└── User & Permission
    ├── Quản lý người dùng
    └── Phân quyền
```

---

### Bước 2 – Phân tích từng chức năng

Với **mỗi chức năng**, BA phải xác định:

**Template phân tích 1 chức năng:**

```
Tên chức năng: [Tên]
Module: [Module]
Mô tả: [Mô tả ngắn gọn chức năng làm gì]

Actor (người thực hiện): [Vai trò người dùng]
Pre-condition (điều kiện trước): [Cần có gì trước khi thực hiện]

Luồng chính (Main Flow):
  1. Người dùng thực hiện hành động A
  2. Hệ thống xử lý B
  3. Hệ thống hiển thị/trả về C

Luồng thay thế (Alternative Flow):
  - Nếu dữ liệu X không hợp lệ → hiển thị lỗi Y
  - Nếu điều kiện Z không thỏa → xử lý W

Post-condition (kết quả): [Trạng thái sau khi hoàn thành]
Business Rules: [Quy tắc nghiệp vụ áp dụng]
Validation: [Những trường dữ liệu cần validate]
```

**Ví dụ – Chức năng Tạo đơn hàng:**

```
Tên chức năng: Tạo đơn hàng bán lẻ
Module: Order Management
Actor: Nhân viên bán hàng

Pre-condition:
  - Nhân viên đã đăng nhập
  - Có ít nhất 1 sản phẩm còn hàng

Luồng chính:
  1. Nhân viên chọn "Tạo đơn hàng mới"
  2. Tìm kiếm và thêm sản phẩm vào đơn
  3. Nhập số lượng
  4. Hệ thống tính tổng tiền
  5. Chọn khách hàng (nếu có)
  6. Áp dụng khuyến mãi/voucher (nếu có)
  7. Chọn phương thức thanh toán
  8. Xác nhận thanh toán
  9. Hệ thống tạo đơn hàng, trừ tồn kho, lưu giao dịch

Post-condition:
  - Đơn hàng được tạo với trạng thái "Completed"
  - Tồn kho được cập nhật
  - Có thể phát hành hóa đơn điện tử

Business Rules:
  - Không cho bán khi số lượng = 0 (trừ khi admin bật tính năng bán âm)
  - Giảm giá thủ công tối đa 20% (cần quyền riêng nếu vượt)
  - Chỉ 1 chương trình khuyến mãi % được áp dụng mỗi đơn

Validation:
  - Số lượng > 0
  - Sản phẩm phải tồn tại và đang hoạt động
  - Phương thức thanh toán phải được chọn
```

---

### Bước 3 – Vẽ sơ đồ quy trình (Process Flow / Activity Diagram)

**BA vẽ bằng Lucidchart, draw.io, Figma, hoặc Confluence:**

Ví dụ luồng Trả hàng:

```
[Nhân viên] → Chọn đơn hàng cần trả
     ↓
[Hệ thống] → Kiểm tra điều kiện trả hàng
     ↓
Hợp lệ? → Không → Hiển thị lỗi, dừng
     ↓ Có
[Nhân viên] → Chọn sản phẩm và số lượng trả
     ↓
[Hệ thống] → Tính số tiền hoàn trả
     ↓
[Nhân viên] → Chọn hình thức hoàn tiền
     ↓
[Hệ thống] → Tạo phiếu trả hàng
     ↓
[Hệ thống] → Cập nhật tồn kho (nếu hàng đủ điều kiện nhập lại)
     ↓
[Hệ thống] → Ghi nhận hoàn tiền
```

---

### Bước 4 – Viết User Stories

**Format chuẩn:**
```
As a [loại người dùng],
I want to [hành động],
So that [lợi ích / mục đích].
```

**Ví dụ:**
```
As a nhân viên bán hàng,
I want to tìm kiếm sản phẩm bằng tên hoặc mã barcode,
So that tôi có thể thêm sản phẩm vào đơn hàng nhanh hơn.

As a quản lý cửa hàng,
I want to xem báo cáo doanh thu theo ngày,
So that tôi có thể theo dõi hiệu quả kinh doanh.
```

---

### Bước 5 – Viết Acceptance Criteria

Với mỗi User Story, BA viết tiêu chí xác nhận:

**Format Given-When-Then:**
```
Given [bối cảnh / điều kiện ban đầu]
When [hành động thực hiện]
Then [kết quả mong đợi]
```

**Ví dụ:**
```
Feature: Tạo đơn hàng

Scenario 1: Tạo đơn thành công
  Given nhân viên đã đăng nhập và có sản phẩm trong giỏ hàng
  When nhân viên chọn thanh toán và xác nhận
  Then hệ thống tạo đơn hàng, hiển thị mã đơn, trừ tồn kho

Scenario 2: Sản phẩm hết hàng
  Given sản phẩm A có số lượng = 0 và tính năng bán âm chưa được bật
  When nhân viên thêm sản phẩm A vào đơn
  Then hệ thống hiển thị thông báo "Sản phẩm hết hàng"

Scenario 3: Áp dụng voucher hết hạn
  Given voucher X đã hết hạn sử dụng
  When nhân viên nhập mã voucher X
  Then hệ thống hiển thị "Voucher không hợp lệ hoặc đã hết hạn"
```

---

### Bước 6 – Xác định phạm vi dự án (Scope)

**PM + BA cùng xác định:**

| Hạng mục | In Scope | Out of Scope | Future Scope |
|----------|----------|--------------|--------------|
| Quản lý sản phẩm | ✓ | | |
| App mobile cho khách hàng | | ✓ | |
| Tích hợp kế toán nội bộ | | ✓ | |
| Loyalty points | | | ✓ |

**Scope Statement phải rõ:**
```
In Scope:
  - Hệ thống web POS (Chrome/Edge)
  - 12 module đã liệt kê
  - Tích hợp MISA cho hóa đơn điện tử
  - Báo cáo theo 5 loại đã thống nhất

Out of Scope:
  - App mobile
  - Tích hợp kế toán ngoài MISA
  - Chức năng thương mại điện tử (bán online)

Future Scope:
  - Chương trình khách hàng thân thiết
  - App mobile quản lý cho quản lý
```

---

### Bước 7 – Viết SRS / Functional Specification

**BA tổng hợp toàn bộ vào tài liệu SRS:**

```
1. Giới thiệu
   1.1 Mục đích tài liệu
   1.2 Phạm vi hệ thống
   1.3 Thuật ngữ

2. Tổng quan hệ thống
   2.1 Mô tả hệ thống
   2.2 Kiến trúc tổng quan
   2.3 Người dùng hệ thống

3. Yêu cầu chức năng (theo từng module)
   3.1 Product Management
   3.2 Inventory Management
   ...

4. Yêu cầu phi chức năng
   4.1 Hiệu năng
   4.2 Bảo mật
   4.3 Khả năng mở rộng

5. Tích hợp bên ngoài
6. Ràng buộc kỹ thuật
```

---

## Tài liệu đầu ra

| Tài liệu | Người tạo | Mục đích |
|----------|-----------|----------|
| SRS | BA | Đặc tả yêu cầu phần mềm đầy đủ |
| Functional Specification | BA | Mô tả chi tiết từng chức năng |
| Scope Statement | PM + BA | Phạm vi chính thức dự án |
| Use Case Diagram | BA | Sơ đồ tương tác |
| Activity Diagram | BA | Sơ đồ luồng nghiệp vụ |
| User Story List | BA | Danh sách user stories |
| Acceptance Criteria | BA | Tiêu chí nghiệm thu từng tính năng |
| RTM (Requirement Traceability Matrix) | BA | Mapping yêu cầu → chức năng → test case |

---

## Requirement Traceability Matrix (RTM) – mẫu

| REQ-ID | Mô tả yêu cầu | Module | Use Case | Test Case | Trạng thái |
|--------|---------------|--------|----------|-----------|------------|
| REQ-001 | Tạo đơn hàng | Order | UC-001 | TC-001 | Done |
| REQ-002 | Trả hàng | Return | UC-010 | TC-015 | In progress |

---

## Checklist trước khi kết thúc giai đoạn

```
□ SRS đã được viết đầy đủ
□ Tất cả module đã có mô tả chức năng
□ Business rules đã được ghi nhận rõ ràng
□ User stories đã có acceptance criteria
□ Scope đã được xác định và khách hàng xác nhận
□ RTM đã được tạo
□ Technical Lead đã review tính khả thi
□ Khách hàng đã sign-off tài liệu BA
```
