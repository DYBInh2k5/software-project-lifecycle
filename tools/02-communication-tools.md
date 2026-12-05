# Công cụ Giao tiếp (Communication Tools)

Dùng bởi: **Toàn đội + Khách hàng**

---

## 1. Slack – Giao tiếp nhóm theo kênh

**Website:** https://slack.com  
**Giá:** Miễn phí (giới hạn 90 ngày lịch sử), từ $7.25/người/tháng  
**Dùng khi:** Giao tiếp hàng ngày trong team, thay thế email nội bộ

### Cấu trúc channel cho dự án
```
#general              → Thông báo chung
#[project-name]       → Channel chính dự án
#[project]-dev        → Dev team (kỹ thuật)
#[project]-qa         → QA team
#[project]-alerts     → Alert từ CI/CD, monitoring tự động
#[project]-client     → Với khách hàng (nếu họ dùng Slack)
#[project]-releases   → Thông báo deploy, release notes
```

### Quy tắc sử dụng Slack hiệu quả
```
✓ Dùng thread khi reply (không flood channel chính)
✓ Tag @person khi cần phản hồi gấp
✓ Dùng emoji reaction để xác nhận đã đọc (✅ = sẽ làm, 👀 = đang xem)
✓ Pin message quan trọng
✓ Tích hợp Jira, GitHub/GitLab để nhận notification tự động
✓ Dùng /remind để nhắc bản thân và người khác
✗ Không nhắn tin riêng về công việc quan trọng → ghi vào kênh chính
✗ Không để khách hàng và dev nói chuyện kỹ thuật trực tiếp mà không có PM
```

### Tích hợp hữu ích
```
Jira → Slack: Nhận thông báo khi task thay đổi trạng thái
GitHub/GitLab → Slack: Nhận thông báo khi PR, merge, pipeline fail
Sentry → Slack: Nhận alert khi có lỗi production
Datadog → Slack: Nhận alert khi hệ thống vượt ngưỡng
Google Calendar → Slack: Nhắc lịch meeting
```

---

## 2. Microsoft Teams – Giao tiếp + họp video

**Website:** https://teams.microsoft.com  
**Giá:** Miễn phí cơ bản, từ $4/người/tháng  
**Dùng khi:** Môi trường doanh nghiệp đã dùng Microsoft 365

### Điểm mạnh của Teams
```
+ Tích hợp sâu với Microsoft 365 (Word, Excel, SharePoint)
+ Họp video chất lượng cao, nhiều người
+ Lưu trữ file trực tiếp trong channel
+ Tích hợp với Azure DevOps
+ Phù hợp khách hàng là doanh nghiệp lớn
```

### Cấu trúc Teams channel
```
Team: [Tên dự án]
  Channel: General
  Channel: Development
  Channel: QA & Testing
  Channel: Client Communication
  Channel: Deployment & Ops
```

---

## 3. Zoom / Google Meet – Họp video

| Công cụ | Miễn phí | Giới hạn | Dùng khi |
|---------|----------|---------|---------|
| Zoom | 40 phút/cuộc | 100 người | Meeting thường xuyên, cần recording |
| Google Meet | Không giới hạn | 100 người | Dùng Google Workspace |
| Microsoft Teams | Không giới hạn | 300 người | Dùng Microsoft 365 |

### Best practices khi họp online
```
Trước họp:
  □ Gửi agenda trước ít nhất 1 tiếng
  □ Chuẩn bị màn hình chia sẻ nếu cần demo
  □ Test mic/camera

Trong họp:
  □ Bắt đầu đúng giờ
  □ Có người ghi chép (PM hoặc BA)
  □ Mute mic khi không nói
  □ Ghi lại mọi quyết định, action items

Sau họp:
  □ Gửi Meeting Minutes trong vòng 24 giờ
  □ Tag từng người với action item của họ
  □ Set deadline rõ ràng
```

---

## 4. Email – Giao tiếp chính thức với khách hàng

### Khi nào dùng email (không dùng chat)
```
✓ Thông báo chính thức (thay đổi scope, timeline, giá)
✓ Gửi tài liệu (proposal, contract, weekly report)
✓ Yêu cầu xác nhận / phê duyệt
✓ Báo cáo tiến độ hàng tuần
✓ Bất kỳ thứ gì cần lưu làm bằng chứng

✗ KHÔNG dùng email cho: chat nhanh, hỏi nhỏ, debug cùng nhau
```

### Template Weekly Status Email
```
Subject: [Tên Dự Án] – Báo Cáo Tiến Độ Tuần [X] (DD/MM – DD/MM)

Kính gửi anh/chị [Tên khách hàng],

TÌNH TRẠNG TỔNG THỂ: 🟢 On Track

HOÀN THÀNH TUẦN NÀY:
✅ Module Product: Hoàn thành API + UI danh sách, chi tiết
✅ Module Category: Hoàn thành CRUD
⚠️ Module Order: Backend 80%, Frontend đang làm (theo kế hoạch)

KẾ HOẠCH TUẦN TỚI:
📌 Hoàn thành Module Order
📌 Bắt đầu Module Payment
📌 QA bắt đầu test Module Product, Category

VẤN ĐỀ / RỦI RO:
⚠️ API MISA chưa nhận được tài liệu → Đề nghị anh/chị hỗ trợ cung cấp
   Ảnh hưởng: Có thể delay tích hợp E-Invoice 3–5 ngày nếu không nhận được trước [Date]

MILESTONE TIẾP THEO:
🏁 Hoàn thành Development → Dự kiến: [Date]

Trân trọng,
[Tên PM]
```

---

## 5. Loom – Ghi màn hình + giọng nói

**Website:** https://www.loom.com  
**Giá:** Miễn phí (25 video), từ $12.50/tháng  
**Dùng khi:** Giải thích vấn đề bằng video thay vì viết dài

### Những tình huống Loom cực kỳ hữu ích
```
QA → Dev: Quay video tái hiện bug (rõ hơn screenshot)
PM → Khách hàng: Demo tính năng mới không cần họp video
Designer → Dev: Giải thích thiết kế phức tạp
Dev → Dev: Handover khi có người join team muộn
Support → Khách hàng: Hướng dẫn sử dụng tính năng
```

---

## Quy tắc giao tiếp cho cả dự án

```
Khẩn cấp (cần phản hồi < 1 giờ):
  → Điện thoại / Slack với @mention

Quan trọng (cần phản hồi trong ngày):
  → Slack / Teams

Chính thức, cần lưu trữ:
  → Email

Thảo luận kỹ thuật phức tạp:
  → Meeting trực tiếp / video call

Tài liệu, hướng dẫn:
  → Confluence / Notion

KHÔNG để thông tin quan trọng chỉ nằm trong chat cá nhân
```
