# Giai đoạn 10 – Triển khai hệ thống (Deployment / Go-live)

## Mục tiêu
Đưa hệ thống vào môi trường thực tế một cách an toàn, không gián đoạn hoạt động kinh doanh của khách hàng.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| DevOps | Chuẩn bị hạ tầng, thực hiện deploy |
| Tech Lead | Giám sát kỹ thuật, xử lý sự cố |
| Backend Dev | Hỗ trợ migration, kiểm tra sau deploy |
| PM | Điều phối, quyết định go-live |
| QA | Smoke test sau deploy |
| Khách hàng | Xác nhận hệ thống hoạt động |

---

## Chuẩn bị hạ tầng

### DevOps cần chuẩn bị:

**1. Server / Cloud:**
```
□ Chọn nhà cung cấp: AWS / Azure / GCP / DigitalOcean / VPS
□ Cấu hình server phù hợp (CPU, RAM, Storage)
□ Cài đặt OS, bảo mật cơ bản
□ Cấu hình firewall
□ Cài đặt Docker / runtime cần thiết
```

**2. Domain & SSL:**
```
□ Mua/cấu hình domain
□ Cấu hình DNS
□ Cài đặt SSL certificate (Let's Encrypt hoặc CA thương mại)
□ Auto-renew SSL
```

**3. Database Production:**
```
□ Cài đặt database server
□ Cấu hình bảo mật (chỉ cho phép app server kết nối)
□ Cấu hình backup tự động
□ Test restore từ backup
□ Cấu hình monitoring
```

**4. CI/CD Pipeline:**
```
□ Setup pipeline tự động (GitLab CI / GitHub Actions)
□ Quy trình: Code merge → Test → Build → Deploy
□ Approval gate trước khi deploy Production
□ Rollback plan
```

**5. Monitoring & Logging:**
```
□ Application monitoring (Datadog / New Relic / Grafana)
□ Error tracking (Sentry)
□ Log aggregation (ELK Stack / CloudWatch)
□ Uptime monitoring (UptimeRobot / Pingdom)
□ Alert khi có sự cố (email / Slack)
```

**6. Backup:**
```
□ Database backup hàng ngày (tự động)
□ Giữ backup ít nhất 30 ngày
□ Test restore định kỳ
□ Backup trước khi deploy lớn
```

---

## Data Migration (Di chuyển dữ liệu cũ)

Nếu khách hàng có dữ liệu từ hệ thống cũ cần chuyển sang:

### Bước 1 – Phân tích dữ liệu nguồn
```
- Dữ liệu đang ở đâu? (Excel, phần mềm cũ, database cũ)
- Cấu trúc dữ liệu như thế nào?
- Chất lượng dữ liệu (có lỗi, trùng lặp không)?
- Khối lượng dữ liệu (bao nhiêu records)?
```

### Bước 2 – Mapping dữ liệu
```
Dữ liệu nguồn → Dữ liệu đích

Ví dụ:
  Excel cột "Tên SP" → products.name
  Excel cột "Mã SP" → products.sku
  Excel cột "Giá bán" → products.price
  Excel cột "Tồn kho" → inventory.quantity
```

### Bước 3 – Làm sạch dữ liệu
```
- Xóa bản ghi trùng lặp
- Điền giá trị thiếu
- Chuẩn hóa định dạng (ngày tháng, số điện thoại...)
- Validate theo schema mới
```

### Bước 4 – Viết Migration Script
```python
# Ví dụ migration sản phẩm từ Excel
def migrate_products(excel_file):
    df = pd.read_excel(excel_file)
    for _, row in df.iterrows():
        product = {
            'name': row['Tên SP'].strip(),
            'sku': row['Mã SP'].strip(),
            'price': float(row['Giá bán']),
            'category_id': map_category(row['Danh mục']),
        }
        db.insert('products', product)
```

### Bước 5 – Test Migration trên Staging
```
- Chạy script trên môi trường staging với data thật
- Kiểm tra số lượng records
- Kiểm tra dữ liệu mẫu
- Báo cáo cho khách hàng xác nhận
```

### Bước 6 – Migration trên Production
```
- Lên lịch migration (ngoài giờ cao điểm)
- Backup toàn bộ trước khi chạy
- Chạy script
- Verify kết quả
- Thông báo cho khách hàng
```

---

## Go-live Checklist

### Trước khi Go-live:
```
Infrastructure:
□ Server hoạt động bình thường
□ Domain trỏ đúng
□ SSL hợp lệ
□ Database kết nối được
□ Backup đã cấu hình

Application:
□ Build production thành công
□ Deploy thành công
□ Môi trường variables đã cấu hình
□ Logging hoạt động
□ Monitoring hoạt động

Data:
□ Data migration hoàn thành
□ Dữ liệu đã được xác nhận
□ Tài khoản admin đã tạo
□ Phân quyền đúng

Integration:
□ MISA kết nối được
□ VNPay / cổng thanh toán hoạt động
□ SMS/Email gửi được

Business:
□ UAT Sign-off đã có
□ Khách hàng sẵn sàng
□ Đội hỗ trợ đã được thông báo
```

### Quy trình go-live:
```
T-1 ngày:
  - Thông báo cho khách hàng
  - Backup toàn bộ Staging
  - Chuẩn bị rollback plan

Ngày Go-live:
  08:00 - Backup database lần cuối
  08:30 - Deploy code lên Production
  09:00 - Chạy migration script (nếu có)
  09:30 - Smoke test toàn hệ thống
  10:00 - Thông báo khách hàng bắt đầu dùng
  
Sau Go-live (48 giờ đầu):
  - PM + Dev + DevOps trực 24/7
  - Monitor chặt mọi lỗi
  - Phản hồi nhanh nhất có thể
```

---

## Rollback Plan

Nếu có sự cố nghiêm trọng sau go-live:

```
Điều kiện rollback:
- Hệ thống crash hoàn toàn
- Mất dữ liệu
- Lỗi nghiêm trọng ảnh hưởng kinh doanh

Quy trình rollback:
1. PM quyết định rollback
2. DevOps restore từ backup trước đó
3. Thông báo khách hàng
4. Tìm nguyên nhân
5. Fix và deploy lại khi đã chắc chắn
```

---

## Tài liệu đầu ra

| Tài liệu | Nội dung |
|----------|----------|
| Deployment Plan | Kế hoạch triển khai chi tiết |
| Go-live Checklist | Danh sách kiểm tra |
| Infrastructure Documentation | Mô tả hạ tầng |
| Deployment Guide | Hướng dẫn deploy cho team |
| Rollback Plan | Phương án xử lý sự cố |
