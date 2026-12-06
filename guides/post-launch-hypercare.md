# Hypercare – Giai đoạn hỗ trợ cao điểm sau Go-live

Hypercare là giai đoạn **ngay sau go-live** khi hệ thống vừa vào thực tế. Đây là thời điểm rủi ro cao nhất vì người dùng thực với data thực với lưu lượng thực.

---

## Thời gian Hypercare

```
Tiêu chuẩn: 2–4 tuần sau go-live
Dự án lớn / phức tạp: 4–8 tuần
Hết Hypercare khi: hệ thống ổn định, không có incident liên tiếp trong 1 tuần

Hypercare ≠ bảo hành
  → Hypercare: hỗ trợ cao điểm ngay sau go-live
  → Bảo hành: giai đoạn dài hơn sau Hypercare, SLA bình thường
```

---

## Ai trực trong Hypercare

```
Tuần 1–2 (Hypercare cao điểm):
  PM:         Có mặt toàn thời gian trong giờ làm việc
  Tech Lead:  Trực, phản hồi trong 30 phút
  Backend Dev key: Trực, phản hồi trong 1 giờ
  DevOps:     Monitoring 24/7, alert đến điện thoại
  BA:         Available để làm rõ nghiệp vụ nhanh
  QA:         Verify fix nhanh

Tuần 3–4 (Hypercare nhẹ hơn):
  PM:         Check hàng ngày
  Tech Lead:  On-call, phản hồi trong 2 giờ
  DevOps:     Monitoring tự động, manual check buổi sáng
```

---

## SLA Hypercare (chặt hơn SLA bình thường)

| Mức độ | Mô tả | Phản hồi | Giải quyết |
|--------|-------|---------|-----------|
| P1 – Critical | Hệ thống down, không bán được hàng | 15 phút | 2 giờ |
| P2 – High | Chức năng quan trọng lỗi (không tạo đơn được) | 30 phút | 4 giờ |
| P3 – Medium | Chức năng hoạt động sai (tính tiền sai) | 2 giờ | 8 giờ |
| P4 – Low | Lỗi nhỏ, cosmetic | 1 ngày | 3 ngày |

---

## Quy trình xử lý incident trong Hypercare

```
Bước 1 – Phát hiện (T+0)
  Nguồn: Alert monitoring / Khách hàng báo / QA phát hiện
  Ai nhận: Người trực nhận NGAY, không chờ đến sáng

Bước 2 – Triage (T+5 phút)
  PM + Tech Lead đánh giá:
    "Vấn đề gì? Ảnh hưởng bao nhiêu người dùng? Có workaround không?"
  Phân loại P1/P2/P3/P4

Bước 3 – Thông báo (T+10 phút)
  P1/P2: PM thông báo khách hàng ngay qua điện thoại
         Nội dung: "Chúng tôi đang xử lý [vấn đề]. Dự kiến [X] giờ.
                    Tạm thời [workaround nếu có]."
  P3/P4: Ghi nhận, xử lý trong SLA, không cần gọi ngay

Bước 4 – Xử lý
  Tech Lead assign dev phù hợp
  Không tự ý deploy fix lên Production khi chưa test
  Thứ tự: Fix → Test nhanh trên Staging → Deploy Production

Bước 5 – Verify
  QA confirm fix hoạt động trên Production
  PM thông báo khách hàng: "Đã xử lý xong lúc [giờ]"

Bước 6 – Post-mortem (trong 24 giờ với P1)
  Viết Incident Report:
    - Vấn đề là gì
    - Bắt đầu lúc nào, resolve lúc nào
    - Root cause
    - Giải pháp đã áp dụng
    - Ngăn chặn tái diễn như thế nào
```

---

## Daily Hypercare Routine

**Mỗi sáng (PM + Tech Lead, 15 phút):**
```
□ Xem Sentry: có error mới nào không?
□ Xem Grafana: hiệu năng hệ thống bình thường không?
□ Xem UptimeRobot: uptime 100% không?
□ Check log lỗi đêm qua
□ Xem feedback / ticket từ khách hàng
□ Brief cho team: có issue nào cần chú ý không
```

**Mỗi chiều (PM):**
```
□ Cập nhật khách hàng: "Hôm nay không có issue" hoặc "Issue X đã xử lý"
□ Ghi lại bất kỳ điều bất thường nào
```

---

## Điều kiện kết thúc Hypercare

```
✓ Không có P1/P2 incident trong 7 ngày liên tiếp
✓ Tất cả P3 đã fix hoặc có kế hoạch rõ ràng
✓ Khách hàng xác nhận hài lòng với tình trạng hệ thống
✓ Monitoring tự động hoạt động tốt, không cần manual check liên tục
✓ Team hỗ trợ (Support) đã được handover và sẵn sàng tiếp nhận

Khi kết thúc Hypercare:
  → PM thông báo chính thức cho khách hàng
  → Chuyển sang SLA bảo trì bình thường
  → Dev team giảm on-call xuống bình thường
  → Conduct Hypercare retrospective nội bộ
```

---

## Hypercare Retrospective (khi kết thúc)

```
Câu hỏi cần trả lời:
  1. Những vấn đề nào xuất hiện mà testing không phát hiện?
  2. QA cần bổ sung test case nào để bắt được vấn đề này sớm hơn?
  3. Phần nào của hệ thống cần monitoring tốt hơn?
  4. Điều gì khiến go-live căng thẳng hơn cần thiết?
  5. Lần sau cần cải thiện gì trong quy trình deploy?

Output: Danh sách cải tiến → đưa vào backlog sprint tới
```
