# Giai đoạn 5 – Ký hợp đồng (Contract & Agreement)

## Mục tiêu
Thống nhất bằng văn bản pháp lý về phạm vi, chi phí, thời gian, trách nhiệm và quyền lợi của cả hai bên trước khi bắt đầu triển khai.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| Sales / Account Manager | Dẫn dắt đàm phán, soạn hợp đồng |
| PM | Xác nhận phạm vi và timeline có thực thi được |
| BA | Xác nhận nội dung phạm vi kỹ thuật |
| Legal / Ban Giám Đốc | Ký duyệt hợp đồng |
| Khách hàng | Đàm phán và ký hợp đồng |

---

## Nội dung hợp đồng phải có

### 1. Thông tin hai bên
```
- Tên đầy đủ và địa chỉ
- Mã số thuế
- Người đại diện có thẩm quyền ký
- Chức danh
```

### 2. Mục tiêu và phạm vi dự án
```
- Tên dự án
- Mô tả hệ thống cần xây dựng
- Phạm vi công việc (In Scope)
- Những gì không thuộc phạm vi (Out of Scope)
- Phụ lục phạm vi chi tiết (kèm theo)
```

### 3. Sản phẩm bàn giao (Deliverables)
```
- Phần mềm đã triển khai
- Source code (theo thỏa thuận)
- Tài liệu kỹ thuật
- Tài liệu hướng dẫn sử dụng
- Database / bản sao lưu
- Tài khoản quản trị
```

### 4. Thời gian thực hiện
```
- Ngày bắt đầu
- Ngày kết thúc dự kiến
- Các mốc bàn giao quan trọng (Milestones)
- Điều kiện gia hạn
```

### 5. Chi phí và thanh toán
```
- Tổng giá trị hợp đồng
- Thuế VAT
- Lịch thanh toán theo giai đoạn:
    + Đặt cọc: XX% khi ký hợp đồng
    + Đợt 2: XX% khi hoàn thành SRS/Design
    + Đợt 3: XX% khi hoàn thành Development
    + Đợt 4: XX% khi UAT sign-off
    + Đợt cuối: XX% khi bàn giao
- Hình thức thanh toán
- Điều kiện thanh toán (thời hạn sau invoice)
```

### 6. Nghiệm thu
```
- Tiêu chí nghiệm thu từng giai đoạn
- Quy trình nghiệm thu
- Thời gian review của khách hàng
- Điều kiện xác nhận nghiệm thu
```

### 7. Bảo hành
```
- Thời gian bảo hành (thường 3–12 tháng)
- Phạm vi bảo hành (lỗi phát sinh, không bao gồm yêu cầu mới)
- Quy trình báo lỗi và xử lý
- SLA (thời gian phản hồi và khắc phục theo mức độ lỗi)
```

### 8. Bảo mật và bảo vệ dữ liệu
```
- Trách nhiệm bảo mật thông tin
- Không tiết lộ thông tin cho bên thứ ba
- Xử lý dữ liệu khi hợp đồng kết thúc
- Tuân thủ PDPA / GDPR nếu áp dụng
```

### 9. Quyền sở hữu trí tuệ
```
- Source code thuộc về ai?
- Tài liệu thuộc về ai?
- Quyền sử dụng thư viện bên thứ ba
- Điều kiện chuyển giao quyền sở hữu
```

### 10. Quản lý thay đổi phạm vi
```
- Quy trình xử lý Change Request
- Ai có quyền duyệt thay đổi
- Cách tính chi phí và thời gian bổ sung
```

### 11. Trách nhiệm mỗi bên

**Trách nhiệm của công ty phần mềm:**
```
- Cung cấp nhân sự đủ năng lực
- Thực hiện đúng phạm vi hợp đồng
- Báo cáo tiến độ định kỳ
- Bàn giao đúng hạn
- Bảo hành theo cam kết
```

**Trách nhiệm của khách hàng:**
```
- Cung cấp thông tin đầy đủ và kịp thời
- Phản hồi yêu cầu xác nhận trong SLA
- Tham gia UAT
- Thanh toán đúng hạn
- Chỉ định đầu mối liên hệ dự án
```

### 12. Điều khoản chấm dứt hợp đồng
```
- Điều kiện một bên được chấm dứt hợp đồng
- Trách nhiệm tài chính khi chấm dứt
- Xử lý tài sản và dữ liệu
```

### 13. Giải quyết tranh chấp
```
- Phương thức giải quyết (thương lượng → trọng tài → tòa án)
- Luật áp dụng
- Địa điểm giải quyết
```

---

## Thống nhất phương thức làm việc (Working Agreement)

Ngoài hợp đồng pháp lý, cần thống nhất cách làm việc hàng ngày:

| Vấn đề | Thống nhất |
|--------|------------|
| PM phía công ty | [Tên] – [Email] – [Phone] |
| Đầu mối khách hàng | [Tên] – [Email] – [Phone] |
| Người duyệt yêu cầu | [Tên] |
| Người nghiệm thu | [Tên] |
| Kênh giao tiếp chính | Email / Slack / Teams |
| Kênh khẩn cấp | Điện thoại |
| Lịch họp định kỳ | Thứ 2 hàng tuần, 9:00 |
| Format báo cáo tiến độ | Email hàng tuần |
| Thời gian phản hồi | Tối đa 24 giờ trong ngày làm việc |
| Quy trình Change Request | Yêu cầu bằng văn bản → đánh giá 3 ngày → phê duyệt |

---

## Những điều PM cần lưu ý trong hợp đồng

```
✓ Phạm vi phải khớp 100% với SRS đã thống nhất
✓ Milestone thanh toán phải gắn với deliverable cụ thể, không chỉ theo thời gian
✓ Thời gian khách hàng review/phản hồi phải được tính vào timeline
✓ Change Request phải có quy trình rõ ràng, tránh scope creep miễn phí
✓ Bảo hành phải nêu rõ "lỗi phát sinh" khác với "yêu cầu mới"
✓ SLA bảo hành phải thực tế (Critical: 4h, High: 8h, Medium: 2 ngày, Low: 5 ngày)
```

---

## Tài liệu đầu ra

| Tài liệu | Người tạo |
|----------|-----------|
| Hợp đồng kinh tế | Sales + Legal |
| Phụ lục phạm vi | BA + PM |
| Kế hoạch thanh toán | Sales + PM |
| Working Agreement | PM |
| Signed Contract | Hai bên ký |
