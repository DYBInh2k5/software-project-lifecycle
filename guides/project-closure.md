# Quy trình đóng dự án (Project Closure)

Dự án không phải kết thúc khi bàn giao xong. Đóng dự án đúng cách giúp công ty học từ kinh nghiệm, giải phóng nguồn lực và duy trì quan hệ khách hàng lâu dài.

---

## Điều kiện để đóng dự án

```
□ UAT Sign-off đã có
□ Tất cả deliverables đã bàn giao theo hợp đồng
□ Thanh toán cuối đã nhận
□ Hypercare period đã kết thúc (nếu áp dụng)
□ Không còn open issue Critical hoặc High từ hợp đồng gốc
□ Tài liệu đã bàn giao đầy đủ
```

---

## Bước 1 – Final Delivery Meeting

**PM tổ chức họp cuối với khách hàng:**

```
Nội dung:
  1. Tóm tắt những gì đã bàn giao
  2. Demo lần cuối nếu khách hàng muốn
  3. Giải quyết câu hỏi còn tồn đọng
  4. Thống nhất các vấn đề còn lại (nếu có) vào bảo hành hoặc CR
  5. Ký Acceptance Certificate

Output: Acceptance Certificate có chữ ký hai bên
```

---

## Bước 2 – Admin Closure

```
Tài chính:
  □ Invoice cuối đã gửi
  □ Thanh toán cuối đã nhận
  □ Đối soát chi phí dự án: thực tế vs kế hoạch

Hợp đồng:
  □ Xác nhận hợp đồng đã hoàn thành nghĩa vụ
  □ Lưu trữ hợp đồng và tài liệu pháp lý

Access:
  □ Revoke quyền truy cập của team vào hệ thống khách hàng
  □ Revoke quyền truy cập khách hàng vào internal tools
  □ Chuyển giao / xóa tài khoản demo, test

Data:
  □ Xóa dữ liệu khách hàng khỏi môi trường dev/test/staging
  □ Lưu trữ backup theo chính sách công ty
```

---

## Bước 3 – Lessons Learned

**PM tổ chức buổi Lessons Learned nội bộ (1–2 giờ):**

```
Người tham gia: PM, BA, Tech Lead, Dev, QA, Designer

Format thảo luận:
  "What went well?"       → Những gì nên tiếp tục làm
  "What didn't go well?"  → Những gì cần cải thiện
  "What surprised us?"    → Những điều không dự đoán được
  "What would we do differently?" → Nếu làm lại sẽ khác gì

Các chủ đề cần cover:
  → Requirement Gathering: có bỏ sót gì không?
  → Planning: estimate có chính xác không?
  → Development: vấn đề kỹ thuật nào tốn thời gian nhất?
  → Testing: loại bug nào xuất hiện nhiều?
  → Deployment: quá trình go-live có vấn đề gì?
  → Communication: giao tiếp với khách hàng có trơn tru không?
  → Timeline: trễ bao nhiêu? Lý do chính?
  → Budget: over/under budget bao nhiêu? Lý do?
```

**Output – Lessons Learned Document:**

```
Dự án: [Tên]
Thời gian: [Start] → [End]
Team: [Danh sách]

NHỮNG GÌ ĐÃ TỐT:
  1. [Điều tốt 1] – [Lý do, context]
  2. ...

NHỮNG GÌ CẦN CẢI THIỆN:
  1. [Vấn đề 1]
     Nguyên nhân: [...]
     Lần sau làm: [...]
  2. ...

SỐ LIỆU DỰ ÁN:
  Thời gian kế hoạch:    X tuần
  Thời gian thực tế:     Y tuần (+Z% / -Z%)
  Ngân sách kế hoạch:    X triệu
  Ngân sách thực tế:     Y triệu (+Z% / -Z%)
  Số bug release:        X (Critical: Y, High: Z)
  Số Change Request:     X
  Customer satisfaction: [Điểm NPS / feedback]

KHUYẾN NGHỊ CHO DỰ ÁN TIẾP THEO:
  1. [Điều cụ thể]
  2. ...
```

---

## Bước 4 – Giải phóng team

```
PM làm:
  □ Cập nhật trạng thái project trên hệ thống nội bộ → Closed
  □ Thông báo Ban Giám Đốc dự án đã đóng
  □ Giải phóng team members về pool hoặc chuyển sang dự án khác
  □ Performance note cho từng thành viên (để HR/Manager biết)
  □ Cảm ơn team (email hoặc họp ngắn)
```

---

## Bước 5 – Nurture quan hệ khách hàng

```
PM / Account Manager làm sau khi đóng dự án:

Ngay sau:
  □ Gửi email cảm ơn khách hàng
  □ Hỏi xin testimonial / case study
  □ Hỏi điểm NPS: "Bạn đánh giá dự án mấy điểm?"

1 tháng sau:
  □ Check-in: "Hệ thống đang hoạt động thế nào?"
  □ Hỏi có vấn đề gì không, có nhu cầu mới không

3–6 tháng sau:
  □ Check-in: báo cáo uptime, hỏi nhu cầu mở rộng
  □ Gửi case study nếu được phép
  □ Giới thiệu tính năng mới của công ty

Mục tiêu: Biến dự án xong thành mối quan hệ dài hạn
```

---

## Project Closure Checklist tổng hợp

```
Delivery:
  □ Acceptance Certificate đã ký
  □ Tất cả deliverables đã bàn giao
  □ Handover document đã hoàn thành
  □ Training đã thực hiện

Admin:
  □ Invoice cuối đã thanh toán
  □ Access đã revoke
  □ Data đã dọn dẹp
  □ Hợp đồng đã lưu trữ

Learning:
  □ Lessons Learned đã có
  □ Lưu vào knowledge base công ty
  □ Case study (nếu áp dụng)

Team:
  □ Team đã được assign sang dự án khác
  □ Performance note đã ghi
  □ Cảm ơn đã gửi

Client:
  □ Email cảm ơn đã gửi
  □ NPS đã thu thập
  □ Account Manager đã tiếp nhận để nurture
```
