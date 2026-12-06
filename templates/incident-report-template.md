# Incident Report Template

Viết Incident Report sau mỗi sự cố Production nghiêm trọng (P1/P2). Mục tiêu là học từ sự cố, không phải tìm người có lỗi.

---

## Thông tin sự cố

| Trường | Nội dung |
|--------|----------|
| **Incident ID** | INC-[YYYY]-[NNN] |
| **Mức độ** | P1 / P2 |
| **Thời gian phát hiện** | DD/MM/YYYY HH:MM |
| **Thời gian resolve** | DD/MM/YYYY HH:MM |
| **Tổng thời gian down** | [X giờ Y phút] |
| **Người phát hiện** | |
| **Người xử lý chính** | |
| **Người viết report** | |
| **Ngày viết** | |

---

## Tóm tắt (1 đoạn)

> [Mô tả ngắn gọn chuyện gì xảy ra, ảnh hưởng gì, giải quyết thế nào]

Ví dụ: *Lúc 14:32 ngày 10/01, hệ thống POS không thể tạo đơn hàng mới do database connection pool bị cạn kiệt. Ảnh hưởng đến 3 cửa hàng trong 47 phút. Vấn đề được giải quyết bằng cách restart connection pool và tăng giới hạn kết nối.*

---

## Timeline sự cố

| Thời gian | Sự kiện |
|-----------|---------|
| HH:MM | [Sự kiện bắt đầu xảy ra / alert kích hoạt] |
| HH:MM | [PM/DevOps nhận alert] |
| HH:MM | [Bắt đầu điều tra] |
| HH:MM | [Xác định nguyên nhân] |
| HH:MM | [Áp dụng fix / workaround] |
| HH:MM | [Hệ thống hoạt động trở lại] |
| HH:MM | [Thông báo khách hàng resolve] |
| HH:MM | [Monitoring xác nhận ổn định] |

---

## Phạm vi ảnh hưởng

```
Người dùng bị ảnh hưởng: [X người / X cửa hàng]
Chức năng bị ảnh hưởng: [Liệt kê]
Dữ liệu bị mất / sai: [Có / Không. Nếu có: mô tả]
Tác động kinh doanh: [VD: không thể bán hàng X phút, ước tính Y đơn hàng bị ảnh hưởng]
```

---

## Root Cause Analysis (Nguyên nhân gốc rễ)

**Triệu chứng (Symptom):**
> [Điều người dùng thấy]

**Nguyên nhân trực tiếp (Immediate Cause):**
> [Điều kỹ thuật gây ra triệu chứng]

**Nguyên nhân gốc rễ (Root Cause):**
> [Tại sao nguyên nhân trực tiếp xảy ra? Dùng "5 Whys" nếu cần]

**Phân tích 5 Whys:**
```
Why 1: Tại sao hệ thống không tạo được đơn hàng?
  → Vì database connection bị từ chối

Why 2: Tại sao connection bị từ chối?
  → Vì connection pool đã đầy (100/100 connections đang dùng)

Why 3: Tại sao pool đầy?
  → Vì có nhiều connection không được release

Why 4: Tại sao connection không được release?
  → Vì query timeout nhưng connection không bị đóng đúng cách

Why 5: Tại sao query timeout không đóng connection?
  → Vì thiếu finally block trong database transaction handler

Root Cause: Code không xử lý đúng connection lifecycle khi có exception
```

---

## Giải pháp đã áp dụng

**Giải pháp tạm thời (Workaround):**
```
[Hành động ngay lập tức để restore service]
VD: Restart application server để clear connection pool
```

**Giải pháp lâu dài (Fix):**
```
[Code/config change để ngăn tái diễn]
VD: Thêm finally block để đảm bảo connection luôn được release
    Cấu hình connection timeout tự động sau 30 giây
    Thêm alert khi connection pool > 80%
```

---

## Action Items để ngăn tái diễn

| Hành động | Người thực hiện | Deadline | Trạng thái |
|-----------|----------------|---------|-----------|
| Fix connection pool leak trong code | [Dev] | | |
| Thêm alert connection pool > 80% | [DevOps] | | |
| Thêm integration test cho database connection | [QA] | | |
| Review tất cả transaction handlers tương tự | [Tech Lead] | | |

---

## Bài học rút ra

**Điều gì giúp resolve nhanh hơn:**
- [VD: Monitoring alert kích hoạt ngay lập tức]

**Điều gì làm chậm quá trình:**
- [VD: Mất 15 phút để xác định vấn đề vì log không đủ chi tiết]

**Cải tiến quy trình:**
- [VD: Cần runbook cho database connection issues]
- [VD: Cần escalation contact list rõ ràng hơn]

---

## Thông báo đã gửi

| Thời gian | Nội dung | Kênh | Người nhận |
|-----------|---------|------|-----------|
| HH:MM | Sự cố đang xảy ra | Điện thoại | Khách hàng |
| HH:MM | Đang điều tra | Email | Khách hàng |
| HH:MM | Đã resolve | Email | Khách hàng + BGĐ |

---

*Báo cáo này được chia sẻ nội bộ. Blameless culture: mục tiêu là cải thiện hệ thống, không phải quy trách nhiệm cá nhân.*
