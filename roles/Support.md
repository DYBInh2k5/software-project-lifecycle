# Vai trò: Support / Maintenance Engineer

## Tổng quan
Support Engineer là người tiếp nhận và xử lý yêu cầu từ khách hàng sau khi hệ thống đã go-live. Giao diện hàng ngày với khách hàng, giải quyết vấn đề nhanh, leo thang đúng cấp khi cần.

---

## Công việc hàng ngày

### 1. Tiếp nhận ticket

```
Kênh tiếp nhận:
  - Email support
  - Hotline
  - Ticket system (Freshdesk, Zendesk, Jira Service Management)
  - Slack/Teams channel

Khi nhận ticket:
  □ Phản hồi xác nhận đã nhận trong SLA
  □ Phân loại: Bug / User Support / Enhancement / New Feature
  □ Đánh giá mức độ: Critical / High / Medium / Low
  □ Assign đúng người xử lý
```

### 2. Phân loại yêu cầu

```
User Support (tự xử lý):
  - "Quên mật khẩu" → Reset password
  - "Không tìm thấy đơn hàng" → Hướng dẫn tìm kiếm
  - "Xuất báo cáo như thế nào" → Hướng dẫn

Bug (chuyển Dev):
  - "Tính tổng tiền sai"
  - "Không lưu được dữ liệu"
  → Tái hiện lỗi, viết bug report, assign Dev

Enhancement / New Feature (chuyển PM/BA):
  - "Muốn thêm cột X vào báo cáo"
  - "Muốn import dữ liệu từ Excel"
  → Ghi nhận, chuyển PM để evaluate
```

### 3. Xử lý sự cố khẩn cấp

```
Quy trình escalation:

Level 1 – Support Engineer:
  - Hỗ trợ sử dụng
  - Lỗi nhỏ có hướng xử lý

Level 2 – Senior Dev / Tech Lead:
  - Bug kỹ thuật cần sửa code
  - Vấn đề hiệu năng

Level 3 – DevOps + Tech Lead:
  - Server down
  - Database lỗi
  - Security incident

Level 4 – PM + Ban Giám Đốc:
  - Mất dữ liệu
  - Sự cố ảnh hưởng kinh doanh nghiêm trọng
```

### 4. Duy trì Runbook

```
Runbook là tài liệu xử lý tình huống thường gặp:

Vấn đề: Khách hàng không đăng nhập được
Nguyên nhân thường gặp:
  1. Sai mật khẩu → Hướng dẫn reset
  2. Tài khoản bị khóa → Vào Admin unlock
  3. Session hết hạn → Đăng nhập lại
  4. Server lỗi → Kiểm tra status page

Vấn đề: In hóa đơn không được
Kiểm tra:
  1. Máy in có kết nối không?
  2. Driver máy in đúng không?
  3. Phần mềm hóa đơn chạy không?
  4. Hóa đơn có trạng thái gì trong hệ thống?
```

### 5. Báo cáo định kỳ

```
Báo cáo hàng tuần cho PM/khách hàng:

Tóm tắt tuần:
  - Số tickets nhận: 15
  - Đã giải quyết: 13
  - Đang xử lý: 2
  - Thời gian phản hồi trung bình: 2.5 giờ

Phân loại:
  - User Support: 8
  - Bug: 5 (đã sửa 4, 1 đang dev)
  - Enhancement: 2 (chờ PM evaluate)

Vấn đề nổi bật:
  - [Mô tả vấn đề quan trọng và cách xử lý]

Khuyến nghị:
  - [Nếu có pattern lỗi lặp lại → đề xuất cải tiến]
```

---

## Kỹ năng cần có

```
Hard Skills:
  - Hiểu hệ thống đang hỗ trợ (đọc được tài liệu, biết dùng thành thạo)
  - SQL cơ bản (query DB để kiểm tra dữ liệu)
  - Đọc được log file
  - Dùng Postman để test API

Soft Skills:
  - Giao tiếp rõ ràng, chuyên nghiệp
  - Bình tĩnh khi khách hàng khó tính
  - Phân tích vấn đề nhanh
  - Biết khi nào cần escalate
```
