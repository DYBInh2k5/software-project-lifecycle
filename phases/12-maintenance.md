# Giai đoạn 12 – Bảo trì & Hỗ trợ (Maintenance & Support)

## Mục tiêu
Đảm bảo hệ thống hoạt động ổn định sau go-live, xử lý lỗi phát sinh, và phát triển thêm theo nhu cầu của khách hàng.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| Support Engineer | Tiếp nhận và xử lý yêu cầu hỗ trợ |
| PM / Account Manager | Quản lý quan hệ khách hàng, phân loại yêu cầu |
| Developer | Sửa lỗi, phát triển tính năng mới |
| DevOps | Monitoring, bảo trì hạ tầng |
| BA | Phân tích yêu cầu mới |

---

## Các loại hỗ trợ sau triển khai

| Loại | Mô tả | Có tính phí? |
|------|-------|-------------|
| Bug Fix (trong bảo hành) | Lỗi phát sinh từ code đã bàn giao | Miễn phí |
| Bug Fix (hết bảo hành) | Lỗi sau thời gian bảo hành | Theo hợp đồng |
| User Support | Hướng dẫn sử dụng | Miễn phí trong gói |
| Performance Optimization | Tối ưu tốc độ, hiệu năng | Theo hợp đồng |
| Security Update | Vá lỗ hổng bảo mật | Theo hợp đồng |
| New Feature | Tính năng mới hoàn toàn | Tính phí |
| Enhancement | Cải tiến tính năng cũ | Tính phí hoặc miễn phí tùy |
| Infrastructure | Mở rộng server, nâng cấp | Tính phí |

---

## SLA (Service Level Agreement)

**PM phải thống nhất với khách hàng:**

| Mức độ | Mô tả | Thời gian phản hồi | Thời gian xử lý |
|--------|-------|-------------------|----------------|
| Critical | Hệ thống ngừng hoạt động, mất dữ liệu | 1 giờ | 4 giờ |
| High | Chức năng quan trọng lỗi | 4 giờ | 8 giờ |
| Medium | Chức năng hoạt động nhưng sai | 8 giờ | 2 ngày |
| Low | Lỗi nhỏ, cosmetic | 1 ngày | 5 ngày |

**Giờ hỗ trợ:** 8:00–17:00, Thứ 2–Thứ 6 (ví dụ)

---

## Quy trình xử lý yêu cầu hỗ trợ

```
Khách hàng gửi yêu cầu (email / ticket / hotline)
         ↓
Support tiếp nhận trong SLA phản hồi
         ↓
Phân loại:
  ├── Hỗ trợ sử dụng → Support tự xử lý
  ├── Bug → Log vào hệ thống, assign Dev
  ├── Enhancement → PM đánh giá, tạo task
  └── New Feature → BA phân tích, PM estimate, báo giá
         ↓
Xử lý → Thông báo tiến độ
         ↓
Hoàn thành → Khách hàng xác nhận → Đóng ticket
```

---

## Công việc bảo trì định kỳ

### Hàng ngày:
```
□ Kiểm tra monitoring dashboard
□ Xem alerts và log lỗi
□ Kiểm tra backup đã chạy
□ Phản hồi ticket từ ngày hôm qua
```

### Hàng tuần:
```
□ Review performance metrics
□ Kiểm tra disk space, memory
□ Review security logs
□ Báo cáo tình trạng cho khách hàng
```

### Hàng tháng:
```
□ Báo cáo uptime
□ Review top issues
□ Cập nhật dependencies có lỗi bảo mật
□ Test restore từ backup
□ Review và optimize query chậm
```

### Hàng quý:
```
□ Security audit
□ Performance review toàn diện
□ Review capacity (cần nâng cấp server không?)
□ Review SLA, đề xuất cải tiến
```

---

## Quản lý yêu cầu phát triển mới

Khi khách hàng muốn thêm tính năng:

```
1. Tiếp nhận yêu cầu
   → Khách hàng gửi mô tả yêu cầu

2. BA phân tích
   → Làm rõ yêu cầu, viết User Story

3. PM estimate
   → Ước lượng thời gian, chi phí

4. Báo giá và phê duyệt
   → Gửi proposal cho khách hàng
   → Khách hàng approve

5. Lập kế hoạch
   → Đưa vào backlog, lên sprint

6. Phát triển → Test → Deploy
   → Quy trình như dự án mới (thu nhỏ)
```

---

## Tài liệu cần duy trì

```
□ Support Ticket Log (lịch sử tất cả ticket)
□ Bug Registry (tất cả lỗi đã fix)
□ Changelog (các phiên bản và thay đổi)
□ Runbook (hướng dẫn xử lý sự cố thường gặp)
□ Infrastructure Diagram (cập nhật khi thay đổi)
□ Database Changes Log
```

---

## Kết thúc hợp đồng bảo trì

Khi hợp đồng bảo trì hết hạn:

```
□ Thông báo cho khách hàng trước 30 ngày
□ Đề xuất gia hạn hoặc hợp đồng mới
□ Nếu không gia hạn:
   - Bàn giao runbook đầy đủ
   - Hướng dẫn tự vận hành
   - Chuyển giao quyền truy cập
   - Lưu trữ tài liệu
```
