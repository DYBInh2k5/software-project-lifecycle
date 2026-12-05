# Giai đoạn 2 – Khảo sát & Thu thập yêu cầu (Requirement Gathering)

## Mục tiêu
Hiểu chính xác khách hàng muốn hệ thống làm gì, quy trình kinh doanh hoạt động ra sao, và chuyển những thông tin đó thành tài liệu có thể dùng để phân tích, thiết kế và phát triển.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| BA | Dẫn dắt toàn bộ, đặt câu hỏi, ghi nhận yêu cầu |
| PM | Điều phối, kiểm soát phạm vi, đảm bảo không bỏ sót |
| Sales | Hỗ trợ kết nối với khách hàng |
| Technical Lead | Đánh giá tính khả thi kỹ thuật |
| UI/UX Designer | Làm rõ nhu cầu giao diện nếu cần |
| Customer | Cung cấp thông tin, xác nhận yêu cầu |
| Key User phía khách hàng | Người dùng thực tế – nguồn thông tin chính xác nhất |

---

## Các kỹ thuật thu thập yêu cầu

| Kỹ thuật | Khi nào dùng |
|----------|--------------|
| Interview (phỏng vấn 1-1) | Khai thác sâu từng nghiệp vụ |
| Workshop (họp nhóm) | Thống nhất nhiều bên cùng lúc |
| Observation (quan sát thực tế) | Hiểu quy trình thực tế tại chỗ |
| Document Analysis | Phân tích tài liệu, biểu mẫu, báo cáo đang dùng |
| Prototype Review | Cho khách hàng xem mockup để xác nhận ý tưởng |
| Survey / Questionnaire | Thu thập ý kiến số lượng lớn |

---

## Quy trình chi tiết

### Bước 1 – Chuẩn bị trước buổi khảo sát

**BA làm:**
- Đọc kỹ Sales Handover Document
- Nghiên cứu ngành nghề của khách hàng
- Chuẩn bị danh sách câu hỏi theo từng nghiệp vụ
- Xác định những người cần phỏng vấn (người dùng cuối, quản lý, IT)
- Thống nhất lịch họp với khách hàng

**PM làm:**
- Xác nhận scope buổi khảo sát
- Phân công ai hỏi phần nào
- Chuẩn bị template ghi chép

---

### Bước 2 – Khảo sát hoạt động kinh doanh

**BA dẫn dắt, hỏi về quy trình hiện tại:**

#### Câu hỏi theo từng nghiệp vụ (ví dụ hệ thống bán lẻ):

**Quản lý sản phẩm:**
```
- Ai tạo và quản lý sản phẩm?
- Sản phẩm có những thuộc tính gì? (tên, mã, giá, đơn vị, ảnh...)
- Có phân loại theo danh mục, nhãn hiệu không?
- Có nhiều giá bán không? (giá sỉ, lẻ, VIP)
- Có theo dõi hạn sử dụng không?
- Có quản lý theo serial number / lot không?
```

**Quản lý kho:**
```
- Nhập hàng từ ai? Quy trình nhập hàng thế nào?
- Có kiểm đếm hàng trước khi nhập kho không?
- Có quản lý nhiều kho / nhiều cửa hàng không?
- Chuyển hàng giữa kho ra sao?
- Kiểm kê định kỳ hay liên tục?
- Khi hàng dưới mức tối thiểu thì xử lý thế nào?
```

**Quản lý đơn hàng:**
```
- Nhân viên tạo đơn hàng như thế nào?
- Có cho phép bán khi hết hàng không?
- Có cho phép đặt trước (pre-order) không?
- Quy trình từ tạo đơn → xác nhận → thanh toán là gì?
- Ai có quyền hủy đơn?
- Khi hủy đơn thì hàng có được hoàn kho không?
```

**Thanh toán:**
```
- Nhận những phương thức thanh toán nào?
- Có cho phép thanh toán nhiều phương thức trên 1 đơn không?
- Có cần đối soát với ngân hàng không?
- Có tích hợp máy POS/PED không?
```

**Khuyến mãi:**
```
- Những loại khuyến mãi đang áp dụng là gì?
- Điều kiện áp dụng?
- Có thể dùng nhiều khuyến mãi cùng lúc không?
- Ai tạo và quản lý chương trình khuyến mãi?
```

**Báo cáo:**
```
- Hiện tại xem báo cáo gì?
- Báo cáo theo ngày / tuần / tháng?
- Ai được xem báo cáo?
- Cần xuất file Excel / PDF không?
```

---

### Bước 3 – Khảo sát người dùng

**BA xác định:**
- Có bao nhiêu loại người dùng?
- Mỗi loại người dùng làm gì trong hệ thống?
- Quyền hạn của từng loại?

**Ví dụ:**

| Người dùng | Chức năng được dùng |
|-----------|---------------------|
| Admin | Toàn bộ hệ thống |
| Quản lý cửa hàng | Xem báo cáo, duyệt đơn, quản lý nhân viên |
| Nhân viên bán hàng | Tạo đơn, thanh toán, trả hàng |
| Kế toán | Xem doanh thu, xuất hóa đơn |
| Nhân viên kho | Nhập xuất kho, kiểm kê |

---

### Bước 4 – Khảo sát tích hợp hệ thống

**BA hỏi:**
```
- Đang dùng phần mềm gì hiện tại?
- Cần đồng bộ dữ liệu với hệ thống nào?
- Phần mềm đó có API không?
- Dữ liệu nào cần đồng bộ? Theo thời gian thực hay định kỳ?
- Ai cung cấp tài liệu API?
```

**Các hệ thống thường tích hợp:**

| Hệ thống | Mục đích |
|----------|----------|
| MISA / FAST / BRAVO | Kế toán, hóa đơn điện tử |
| VNPay / MoMo / ZaloPay | Thanh toán online |
| KiotViet / SAPO | Đồng bộ sản phẩm, đơn hàng |
| VNPT / Viettel | SMS, hóa đơn điện tử |
| SendGrid / Mailgun | Email thông báo |
| Firebase | Push notification mobile |

---

### Bước 5 – Làm rõ quy tắc nghiệp vụ (Business Rules)

Đây là phần quan trọng nhất. BA phải hỏi rất cụ thể:

**Ví dụ các câu hỏi xác định business rules:**

```
Trả hàng:
- Được phép trả trong bao nhiêu ngày?
- Hàng nào được trả, hàng nào không?
- Ai có quyền duyệt trả hàng?
- Tiền hoàn lại theo hình thức nào?
- Hàng trả có nhập lại kho không?

Khuyến mãi:
- Khuyến mãi % hay số tiền cố định?
- Có thể cộng dồn nhiều khuyến mãi không?
- Khuyến mãi áp dụng trên đơn hàng hay từng sản phẩm?
- Ai có quyền tạo / duyệt khuyến mãi?

Phân quyền:
- Có bao nhiêu cấp quyền?
- Quyền có theo vai trò hay từng người?
- Có cần giới hạn theo chi nhánh không?
```

---

### Bước 6 – Ghi nhận và xác nhận yêu cầu

**BA làm:**
- Ghi lại toàn bộ trong Meeting Minutes ngay sau họp
- Tổng hợp vào Requirement List
- Gửi cho khách hàng review và xác nhận trong 2–3 ngày
- Làm rõ những điểm còn mơ hồ
- Đánh dấu những yêu cầu "cần xác nhận thêm"

**PM làm:**
- Kiểm tra xem có yêu cầu nào bị bỏ sót không
- Đánh giá sơ bộ độ phức tạp
- Flag những yêu cầu có nguy cơ scope creep

---

## Tài liệu đầu ra

| Tài liệu | Người tạo | Nội dung |
|----------|-----------|----------|
| Meeting Minutes | BA | Biên bản từng cuộc họp |
| Requirement List | BA | Danh sách toàn bộ yêu cầu |
| BRD (Business Requirements Document) | BA | Mô tả yêu cầu nghiệp vụ chi tiết |
| Process Flow | BA | Sơ đồ quy trình nghiệp vụ |
| Use Case Diagram | BA | Tương tác người dùng – hệ thống |
| User Stories | BA | Yêu cầu từ góc nhìn người dùng |
| Acceptance Criteria | BA | Tiêu chí xác nhận chức năng |

---

## Checklist BA trước khi kết thúc giai đoạn

```
□ Đã khảo sát toàn bộ module / chức năng
□ Đã xác định đủ người dùng và quyền hạn
□ Đã làm rõ toàn bộ business rules quan trọng
□ Đã xác định các hệ thống cần tích hợp
□ Khách hàng đã xác nhận yêu cầu bằng văn bản
□ PM đã review và xác nhận phạm vi
□ Những điểm còn mơ hồ đã được ghi nhận để làm rõ tiếp
```

---

## Lỗi thường gặp

| Lỗi | Hậu quả |
|-----|---------|
| Chỉ hỏi quản lý, không hỏi người dùng thực tế | Yêu cầu không phản ánh đúng thực tế |
| Không ghi lại biên bản, chỉ nhớ miệng | Tranh cãi về yêu cầu sau này |
| Chấp nhận yêu cầu mơ hồ ("làm đẹp", "dễ dùng") | Dev không biết làm gì |
| Không hỏi về exception / edge case | Bug phát sinh khi dùng thực tế |
| Không xác nhận với khách hàng bằng văn bản | Không có cơ sở pháp lý khi tranh chấp |
