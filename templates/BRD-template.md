# Business Requirements Document (BRD)

**Dự án:** [Tên dự án]  
**Phiên bản:** 1.0  
**Ngày:** DD/MM/YYYY  
**Người tạo:** [Tên BA]  
**Trạng thái:** Draft / Review / Approved  

---

## Lịch sử thay đổi

| Phiên bản | Ngày | Người thay đổi | Mô tả thay đổi |
|-----------|------|----------------|----------------|
| 1.0 | DD/MM/YYYY | [Tên] | Tạo mới |
| 1.1 | DD/MM/YYYY | [Tên] | [Thay đổi] |

---

## 1. Giới thiệu

### 1.1 Mục đích tài liệu
[Mô tả mục đích của tài liệu này, dùng cho ai, đọc để làm gì]

### 1.2 Phạm vi
[Mô tả phạm vi hệ thống sẽ được xây dựng]

### 1.3 Thuật ngữ
| Thuật ngữ | Giải thích |
|-----------|-----------|
| POS | Point of Sale – điểm bán hàng |
| SKU | Stock Keeping Unit – mã quản lý kho |
| [Thêm] | [Giải thích] |

---

## 2. Thông tin dự án

### 2.1 Thông tin khách hàng
- **Tên công ty:** [Tên]
- **Ngành nghề:** [Ngành]
- **Quy mô:** [Nhân sự, chi nhánh]
- **Người đại diện:** [Tên + chức danh]
- **Người liên hệ dự án:** [Tên + email + phone]

### 2.2 Bối cảnh kinh doanh
[Mô tả doanh nghiệp đang hoạt động như thế nào, vấn đề hiện tại là gì]

**Vấn đề hiện tại:**
- [Vấn đề 1]
- [Vấn đề 2]

**Mục tiêu dự án:**
- [Mục tiêu 1]
- [Mục tiêu 2]

**Lợi ích kỳ vọng:**
- [Lợi ích 1]
- [Lợi ích 2]

---

## 3. Stakeholders

| Vai trò | Tên | Trách nhiệm |
|---------|-----|-------------|
| Project Sponsor | [Tên] | Phê duyệt ngân sách, quyết định chiến lược |
| Business Owner | [Tên] | Xác nhận yêu cầu nghiệp vụ |
| Key User | [Tên] | Đại diện người dùng cuối |
| PM | [Tên] | Quản lý dự án |
| BA | [Tên] | Phân tích yêu cầu |

---

## 4. Yêu cầu nghiệp vụ

### 4.1 [Module 1 – Ví dụ: Quản lý sản phẩm]

**Mô tả:** [Mô tả ngắn gọn module này làm gì]

**Yêu cầu chức năng:**

| REQ-ID | Mô tả yêu cầu | Độ ưu tiên | Ghi chú |
|--------|---------------|------------|---------|
| REQ-001 | Nhân viên có thể thêm sản phẩm mới | Must Have | |
| REQ-002 | Nhân viên có thể sửa thông tin sản phẩm | Must Have | |
| REQ-003 | Có thể tìm kiếm sản phẩm theo tên/mã | Must Have | |
| REQ-004 | Xuất danh sách sản phẩm ra Excel | Should Have | |

**Quy tắc nghiệp vụ:**
- [BR-001] [Mô tả quy tắc 1]
- [BR-002] [Mô tả quy tắc 2]

### 4.2 [Module 2 – Thêm module]

[Lặp lại cấu trúc trên]

---

## 5. Yêu cầu phi chức năng

| Hạng mục | Yêu cầu |
|----------|---------|
| Hiệu năng | Trang load trong vòng 2 giây |
| Người dùng đồng thời | Hỗ trợ XX người dùng cùng lúc |
| Availability | 99.5% uptime trong giờ làm việc |
| Bảo mật | HTTPS, JWT authentication, RBAC |
| Trình duyệt | Chrome, Edge (phiên bản 2 năm gần nhất) |
| Thiết bị | Responsive cho màn hình ≥ 1024px |

---

## 6. Phạm vi dự án

### In Scope (thuộc phạm vi)
- [Module/Chức năng 1]
- [Module/Chức năng 2]

### Out of Scope (không thuộc phạm vi)
- [Chức năng 1] – Lý do: [...]
- [Chức năng 2] – Lý do: [...]

### Future Scope (dự kiến tương lai)
- [Chức năng 1]

---

## 7. Tích hợp hệ thống

| Hệ thống | Mục đích | Phương thức | Trạng thái |
|----------|----------|-------------|-----------|
| MISA | Phát hành hóa đơn điện tử | REST API | Cần confirm API |
| VNPay | Thanh toán online | REST API | API sẵn có |

---

## 8. Giả định và ràng buộc

**Giả định:**
- [Giả định 1: VD: Khách hàng sẽ cung cấp dữ liệu sạch để import]
- [Giả định 2]

**Ràng buộc:**
- [Ràng buộc 1: VD: Phải hoàn thành trước ngày 30/06]
- [Ràng buộc 2: VD: Ngân sách tối đa XXX triệu]

---

## 9. Phê duyệt

| Vai trò | Tên | Chữ ký | Ngày |
|---------|-----|--------|------|
| Khách hàng | [Tên] | | |
| PM | [Tên] | | |
| BA | [Tên] | | |
