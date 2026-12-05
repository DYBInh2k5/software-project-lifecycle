# Giai đoạn 11 – Bàn giao & Đào tạo (Handover & Training)

## Mục tiêu
Chuyển giao đầy đủ hệ thống, tài liệu và kiến thức cho khách hàng để họ có thể vận hành độc lập.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| PM | Điều phối toàn bộ bàn giao |
| BA | Bàn giao tài liệu nghiệp vụ, hỗ trợ đào tạo |
| Tech Lead | Bàn giao tài liệu kỹ thuật |
| DevOps | Bàn giao thông tin hạ tầng, tài khoản |
| QA | Bàn giao tài liệu test |
| Khách hàng | Nhận bàn giao, tham gia đào tạo |

---

## Danh sách bàn giao

### 1. Hệ thống vận hành
```
□ URL hệ thống Production
□ Tài khoản Admin
□ Tài khoản từng vai trò người dùng
□ Chứng chỉ SSL
□ Thông tin server / hosting
```

### 2. Source Code (theo thỏa thuận hợp đồng)
```
□ Repository (GitHub / GitLab)
□ Quyền truy cập repo
□ Hướng dẫn cài đặt môi trường dev (README)
□ Hướng dẫn deploy
```

### 3. Database
```
□ Thông tin kết nối database
□ Backup mới nhất
□ Schema documentation
□ Hướng dẫn backup và restore
```

### 4. Tài liệu kỹ thuật
```
□ Architecture Document
□ Database Schema
□ API Documentation (Swagger)
□ Deployment Guide
□ Environment Setup Guide
□ Infrastructure Diagram
```

### 5. Tài liệu nghiệp vụ
```
□ BRD (Business Requirements Document)
□ SRS (Software Requirements Specification)
□ User Stories
□ Process Flow Diagram
```

### 6. Tài liệu hướng dẫn sử dụng
```
□ User Manual (hướng dẫn từng chức năng)
□ Quick Start Guide
□ FAQ
□ Video hướng dẫn (nếu có)
```

### 7. Tài liệu QA
```
□ Test Plan
□ Test Case
□ Bug Report (đã đóng)
```

---

## Đào tạo người dùng

### Lên kế hoạch đào tạo:

```
Xác định:
- Bao nhiêu người cần đào tạo?
- Phân theo vai trò (admin, nhân viên bán hàng, kế toán...)
- Thời gian đào tạo mỗi nhóm
- Địa điểm (tại chỗ hay online)
- Ai phụ trách đào tạo từng phần
```

### Nội dung đào tạo theo vai trò:

**Admin / Quản lý:**
```
Module 1: Tổng quan hệ thống (30 phút)
  - Kiến trúc hệ thống
  - Các module chính
  - Quy trình backup

Module 2: Quản lý người dùng (30 phút)
  - Tạo/sửa/xóa tài khoản
  - Phân quyền
  - Đặt lại mật khẩu

Module 3: Cấu hình hệ thống (60 phút)
  - Cấu hình sản phẩm
  - Cấu hình khuyến mãi
  - Cấu hình hóa đơn điện tử

Module 4: Báo cáo (30 phút)
  - Xem các loại báo cáo
  - Xuất file
  - Lọc theo thời gian
```

**Nhân viên bán hàng:**
```
Module 1: Đăng nhập & tổng quan (15 phút)
  - Đăng nhập
  - Giao diện POS

Module 2: Bán hàng (45 phút)
  - Tạo đơn hàng
  - Tìm kiếm sản phẩm
  - Áp dụng khuyến mãi/voucher
  - Thanh toán
  - In hóa đơn

Module 3: Trả hàng (20 phút)
  - Tìm đơn hàng
  - Xử lý trả hàng

Module 4: Xử lý tình huống thường gặp (20 phút)
  - Máy in lỗi
  - Hệ thống chậm
  - Cách liên hệ hỗ trợ
```

**Nhân viên kho:**
```
Module 1: Nhập kho (30 phút)
Module 2: Xuất kho (20 phút)
Module 3: Kiểm kê (20 phút)
Module 4: Xem tồn kho (15 phút)
```

### Phương pháp đào tạo:
```
1. Giới thiệu lý thuyết ngắn (20%)
2. Demo thực tế trên hệ thống Staging (40%)
3. Học viên tự thực hành có hướng dẫn (30%)
4. Q&A và xử lý tình huống (10%)
```

---

## Nghiệm thu & Thanh toán cuối

**PM kiểm tra trước khi ký nghiệm thu:**

```
□ Tất cả deliverables đã bàn giao theo hợp đồng
□ Tất cả bug từ UAT đã được xử lý (theo thỏa thuận)
□ Khách hàng đã nhận tài liệu
□ Khách hàng đã được đào tạo
□ Khách hàng xác nhận hài lòng
□ Change Requests đã được xử lý hoặc có kế hoạch
□ Điều kiện thanh toán cuối đã đủ
```

---

## Tài liệu đầu ra

| Tài liệu | Người tạo |
|----------|-----------|
| Handover Document | PM |
| User Manual | BA / Tech Writer |
| Technical Manual | Tech Lead |
| Training Record (danh sách người đã đào tạo) | PM / BA |
| Acceptance Certificate | Khách hàng ký |
| Final Delivery Checklist | PM |
| Lessons Learned | PM |
