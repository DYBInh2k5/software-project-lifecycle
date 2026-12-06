# Ma trận quyền quyết định (Decision Authority Matrix)

Tài liệu này xác định rõ: **ai có quyền quyết định gì** trong dự án. Mục tiêu là tránh tình trạng quyết định bị treo vì không ai biết ai phải chốt.

---

## RACI Model

Mỗi quyết định / hoạt động cần xác định:

| Chữ | Nghĩa | Vai trò |
|-----|-------|---------|
| **R** – Responsible | Người thực hiện | Làm việc thực tế |
| **A** – Accountable | Người chịu trách nhiệm | Ra quyết định cuối, chịu kết quả |
| **C** – Consulted | Người được tham vấn | Cho ý kiến trước khi quyết định |
| **I** – Informed | Người được thông báo | Nhận thông tin sau khi có quyết định |

**Quy tắc:** Mỗi hoạt động chỉ có **1 người A** (Accountable). Nếu có 2 người A = không ai chịu trách nhiệm.

---

## Ma trận RACI cho dự án phần mềm

| Hoạt động | Ban GĐ | PM | BA | Tech Lead | Dev | QA | Designer | DevOps | Sales | Khách hàng |
|-----------|--------|----|----|-----------|-----|----|-----------|---------|----|------------|
| **Phê duyệt báo giá / hợp đồng** | A | C | - | C | - | - | - | - | R | A |
| **Xác nhận phạm vi dự án** | I | A | R | C | - | - | - | - | C | C |
| **Phê duyệt tài liệu BA (SRS)** | - | A | R | C | C | C | - | - | - | **A** |
| **Phê duyệt thiết kế UI/UX** | - | I | C | - | - | - | R | - | - | **A** |
| **Quyết định tech stack** | - | I | - | **A** | C | C | - | C | - | - |
| **Phê duyệt kiến trúc hệ thống** | - | I | - | **A** | C | - | - | C | - | - |
| **Assign task cho Dev** | - | **A** | - | R | I | - | - | - | - | - |
| **Approve Pull Request** | - | - | - | **A** | R | - | - | - | - | - |
| **Quyết định deploy lên Staging** | - | **A** | - | C | - | I | - | R | - | - |
| **Quyết định deploy lên Production** | - | **A** | - | C | - | C | - | R | - | I |
| **Xử lý Change Request** | - | **A** | R | C | - | - | - | - | C | C |
| **Quyết định accept bug as-is** | - | **A** | C | C | - | R | - | - | - | C |
| **UAT Sign-off** | - | I | C | - | - | C | - | - | - | **A** |
| **Go-live decision** | I | **A** | C | C | - | C | - | C | - | C |
| **Quyết định rollback** | - | **A** | - | C | C | - | - | R | - | I |
| **Phê duyệt chi phí phát sinh** | **A** | C | - | - | - | - | - | - | R | I |
| **Thuê / đổi nhân sự dự án** | **A** | C | - | C | - | - | - | - | - | - |

---

## Ngưỡng leo thang (Escalation Thresholds)

Khi nào PM phải leo thang lên Ban Giám Đốc:

```
Tài chính:
  → Chi phí phát sinh > 20% ngân sách gốc
  → Cần mua tool/service > 10 triệu không có trong kế hoạch

Tiến độ:
  → Trễ milestone > 2 tuần
  → Rủi ro trễ bàn giao > 1 tháng

Phạm vi:
  → Change Request làm tăng scope > 30%
  → Khách hàng yêu cầu thay đổi ảnh hưởng kiến trúc hệ thống

Nhân sự:
  → Dev/BA/Tech Lead key nghỉ việc giữa dự án
  → Conflict trong team không giải quyết được

Quan hệ khách hàng:
  → Khách hàng đe dọa hủy hợp đồng
  → Tranh chấp pháp lý
```

Khi nào PM phải hỏi khách hàng trước khi hành động:

```
→ Thay đổi bất kỳ thứ gì đã được sign-off (design, SRS, scope)
→ Trễ milestone quan trọng
→ Phát hiện yêu cầu mâu thuẫn trong tài liệu
→ Lỗi trên Production ảnh hưởng hoạt động kinh doanh
→ Cần dữ liệu từ khách hàng để tiếp tục
```

---

## Ma trận quyết định kỹ thuật

Những quyết định kỹ thuật thường gây tranh cãi:

| Quyết định | Người quyết định | Người tham vấn | Ghi chú |
|-----------|-----------------|---------------|---------|
| Chọn database | Tech Lead | Backend Dev, DevOps | Dựa trên yêu cầu kỹ thuật |
| Chọn framework Frontend | Tech Lead | Frontend Dev | Dựa trên skill team |
| Thêm thư viện mới | Tech Lead | Dev liên quan | Kiểm tra license |
| Thay đổi schema DB đã có | Tech Lead | Backend Dev, PM | Cần migration plan |
| Thay đổi API interface | Tech Lead + BA | Dev, QA | Ảnh hưởng tích hợp |
| Quyết định refactor lớn | Tech Lead | PM | PM cần biết impact tiến độ |
| Dùng service bên ngoài (SaaS) | Tech Lead | PM, DevOps | PM cần duyệt chi phí |

---

## Template Change Request Decision

Khi có thay đổi yêu cầu:

```
Mức độ thay đổi → Ai phê duyệt:

Minor (< 1 ngày dev, không ảnh hưởng milestone):
  → PM quyết định, không cần họp

Medium (1–3 ngày dev, ảnh hưởng sprint nhưng không milestone):
  → PM + Tech Lead đánh giá → PM quyết định
  → Thông báo khách hàng về điều chỉnh nhỏ

Major (> 3 ngày dev hoặc ảnh hưởng milestone):
  → PM + Tech Lead estimate → Trình khách hàng
  → Khách hàng phê duyệt bằng văn bản trước khi làm

Critical (ảnh hưởng kiến trúc hoặc > 30% scope):
  → Họp đầy đủ: PM + Tech Lead + BA + khách hàng
  → Có thể cần renegotiate hợp đồng
  → Ban Giám Đốc được thông báo
```
