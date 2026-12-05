# Giai đoạn 9 – Nghiệm thu khách hàng (UAT)

## Mục tiêu
Khách hàng xác nhận hệ thống đáp ứng đúng nhu cầu kinh doanh đã thống nhất và sẵn sàng để triển khai thực tế.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| Khách hàng / Key User | Thực hiện UAT, phản hồi |
| PM | Điều phối, giải quyết vấn đề |
| BA | Hỗ trợ giải thích nghiệp vụ |
| QA | Hỗ trợ kỹ thuật, theo dõi issue |
| Dev | Sửa lỗi nhanh nếu cần |

---

## Chuẩn bị UAT

### PM chuẩn bị:
```
□ Môi trường Staging đã sẵn sàng
□ Dữ liệu demo đã được chuẩn bị
□ Tài khoản khách hàng đã tạo
□ UAT Test Case đã gửi khách hàng trước
□ Lịch UAT đã thống nhất
□ Kênh báo cáo lỗi UAT đã xác định (email / form / Jira)
```

### Dữ liệu demo cần có:
```
- Sản phẩm mẫu (đủ các loại)
- Khách hàng mẫu
- Nhân viên mẫu với các phân quyền khác nhau
- Chương trình khuyến mãi mẫu
- Voucher mẫu
- Đơn hàng mẫu (các trạng thái khác nhau)
```

---

## Quy trình UAT

### Bước 1 – Kick-off UAT
- Hướng dẫn khách hàng cách thực hiện UAT
- Giải thích UAT Test Case
- Hướng dẫn cách báo cáo lỗi
- Thống nhất thời gian UAT (thường 1–2 tuần)

### Bước 2 – Khách hàng thực hiện UAT
Khách hàng test theo kịch bản nghiệp vụ thực tế:

**Ví dụ kịch bản UAT hệ thống POS:**

```
Kịch bản 1: Bán hàng thông thường
  1. Nhân viên A đăng nhập
  2. Tạo đơn hàng cho khách lẻ
  3. Thêm 3 sản phẩm khác nhau
  4. Áp dụng voucher SALE50
  5. Thanh toán bằng tiền mặt
  6. In hóa đơn
  7. Kiểm tra báo cáo cuối ngày

Kịch bản 2: Trả hàng
  1. Tìm đơn hàng vừa tạo
  2. Yêu cầu trả 1 sản phẩm
  3. Chọn lý do trả hàng
  4. Xác nhận trả hàng
  5. Kiểm tra tồn kho đã cập nhật
  6. Kiểm tra hoàn tiền

Kịch bản 3: Quản lý nhân viên
  1. Admin tạo tài khoản nhân viên mới
  2. Phân quyền chỉ được bán hàng
  3. Đăng nhập bằng tài khoản mới
  4. Xác nhận nhân viên không thấy báo cáo
```

### Bước 3 – Phân loại vấn đề phát sinh

**Loại 1: Bug (lỗi hệ thống)**
```
Định nghĩa: Hệ thống hoạt động sai so với tài liệu đã thống nhất
Xử lý: Dev sửa, không tính chi phí phát sinh
Ví dụ: Tính tổng tiền sai, không lưu được dữ liệu
```

**Loại 2: Change Request (yêu cầu thay đổi)**
```
Định nghĩa: Khách hàng muốn thay đổi / bổ sung so với phạm vi ban đầu
Xử lý: BA đánh giá → PM estimate thời gian + chi phí → khách hàng phê duyệt
Ví dụ: "Tôi muốn thêm cột dữ liệu này vào báo cáo"
```

**Loại 3: Hiểu sai nghiệp vụ**
```
Định nghĩa: Hai bên hiểu khác nhau về cùng một yêu cầu
Xử lý: BA và khách hàng họp làm rõ → xác định đây là bug hay CR
Ví dụ: "Tôi nghĩ 'trả hàng' là hoàn tiền, nhưng hệ thống ghi công nợ"
```

### Bước 4 – Theo dõi UAT Issue List

**PM/QA quản lý danh sách issue từ UAT:**

| Issue ID | Mô tả | Loại | Mức độ | Người xử lý | Deadline | Trạng thái |
|----------|-------|------|--------|-------------|----------|-----------|
| UAT-001 | Tổng tiền tính sai | Bug | High | Backend Dev | 15/03 | In Progress |
| UAT-002 | Thêm cột "Ghi chú" vào báo cáo | CR | Low | PM đánh giá | - | Pending |
| UAT-003 | Nút "Hủy" không hoạt động | Bug | Medium | Frontend | 14/03 | Fixed |

### Bước 5 – Sign-off UAT

**Khi khách hàng hài lòng:**
- Khách hàng ký vào UAT Sign-off Document
- Xác nhận hệ thống đạt yêu cầu
- Liệt kê những vấn đề còn tồn đọng (nếu có) và phương án xử lý

---

## UAT Sign-off Document

```
DỰ ÁN: [Tên dự án]
Ngày: [Date]
Phiên bản: [v1.0]

Chúng tôi, [Tên khách hàng], xác nhận đã hoàn thành 
việc kiểm tra nghiệm thu hệ thống và xác nhận:

✓ Hệ thống đáp ứng các yêu cầu đã thống nhất
✓ Các chức năng chính hoạt động đúng
✓ Dữ liệu được lưu trữ và hiển thị chính xác

Những vấn đề còn tồn đọng:
1. [Vấn đề 1] – Phương án: [Xử lý trong vòng X ngày sau go-live]

Chữ ký xác nhận:
  Phía khách hàng: _____________ Ngày: _____
  Phía công ty: _____________ Ngày: _____
```

---

## Lỗi thường gặp trong UAT

| Lỗi | Phòng tránh |
|-----|------------|
| Khách hàng test sai kịch bản, kết luận là bug | Hướng dẫn rõ cách test trước |
| Khách hàng đưa ra yêu cầu mới trong UAT như là bug | Phân loại rõ Bug vs CR ngay từ đầu |
| UAT kéo dài vô hạn | Giới hạn thời gian UAT trong hợp đồng |
| Không có UAT Sign-off trước khi go-live | Bắt buộc ký trước khi deploy Production |
| Dev sửa bug UAT nhưng phá tính năng khác | Luôn chạy regression test sau mỗi fix |
