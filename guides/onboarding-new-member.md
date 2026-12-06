# Onboarding thành viên mới vào dự án đang chạy

Khi có người join team giữa chừng, thiếu context là rủi ro lớn nhất. File này là checklist và kịch bản để ramp-up nhanh mà không làm chậm team.

---

## Checklist PM chuẩn bị trước ngày đầu

```
Access & Tools:
  □ Jira: tạo tài khoản, add vào project, giải thích workflow
  □ GitHub/GitLab: thêm vào repo với quyền phù hợp
  □ Figma: thêm vào project (view hoặc edit)
  □ Confluence/Notion: thêm vào space dự án
  □ Slack: thêm vào đúng channels (#project, #dev, #alerts...)
  □ Staging environment: tạo tài khoản test
  □ Email domain nội bộ nếu cần

Tài liệu cần đọc (PM gửi trước):
  □ Project Charter (tổng quan dự án)
  □ SRS / tài liệu BA phần họ sẽ làm
  □ Architecture document
  □ README + setup hướng dẫn chạy local
  □ Coding standards / conventions
  □ Git branching strategy
  □ Các quyết định kỹ thuật quan trọng (ADRs)
```

---

## Ngày 1 – Orientation (PM dẫn, 2 giờ)

```
30 phút – Tổng quan dự án:
  "Dự án này đang giải quyết vấn đề gì cho khách hàng [tên]?"
  "Chúng ta đang ở giai đoạn nào? Milestone tiếp theo là gì?"
  "Những rủi ro lớn nhất hiện tại là gì?"

30 phút – Tổng quan kỹ thuật (Tech Lead dẫn):
  "Kiến trúc hệ thống trông như thế nào?"
  "Tech stack đang dùng là gì, tại sao chọn vậy?"
  "Những module nào đã xong, đang làm, chưa làm?"
  "Những vấn đề kỹ thuật đang tồn đọng là gì?"

30 phút – Setup môi trường:
  → Clone repo
  → Chạy docker-compose
  → Verify ứng dụng chạy được local
  → Có thể gọi được API trên staging

30 phút – Làm quen task đầu tiên:
  → Assign 1 task nhỏ, rõ ràng (bug nhỏ hoặc feature nhỏ)
  → Mục đích: hiểu workflow, không phải làm ngay
```

---

## Tuần 1 – Ramp-up

**Buddy system:** Assign 1 người trong team làm "buddy" – người mới hỏi trực tiếp người này thay vì interrupt cả team.

```
Ngày 2–3: Shadow work
  → Buddy pair-program với người mới 2–3 giờ
  → Người mới đọc code, hỏi tại sao code viết vậy
  → Không được code một mình task lớn

Ngày 4–5: First task
  → Hoàn thành task nhỏ đầu tiên từ đầu đến cuối
  → Buddy review code
  → Tự tạo PR, follow toàn bộ process

Cuối tuần 1: PM check-in 15 phút
  "Điều gì chưa rõ nhất?"
  "Điều gì khó khăn nhất?"
  "Cần hỗ trợ gì từ team?"
```

---

## Tuần 2–4 – Integration

```
Tuần 2: Tham gia standup bình thường, contribute trong sprint planning
Tuần 3: Tự pick task không cần buddy pair
Tuần 4: Có thể review code của người khác

Dấu hiệu onboarding thành công:
  ✓ Hiểu được business logic của module mình làm
  ✓ Tự debug được lỗi không cần hỏi mọi người
  ✓ Code pass review lần đầu (không phải sửa nhiều)
  ✓ Tham gia đóng góp ý kiến trong ceremonies
```

---

## Onboarding theo vai trò

### Developer mới
```
Ưu tiên đọc:
  1. README + setup guide
  2. Architecture document
  3. Database schema
  4. API documentation (Swagger)
  5. Coding standards

Task đầu tiên lý tưởng:
  → Bug nhỏ trong module quen thuộc
  → Viết unit test cho code có sẵn
  → Thêm 1 trường vào API có sẵn
```

### BA mới
```
Ưu tiên đọc:
  1. BRD + SRS (toàn bộ)
  2. Meeting Minutes của 4 tuần gần nhất
  3. Change Request log
  4. Open issues / pending decisions

Việc đầu tiên:
  → Shadow 1 buổi họp với khách hàng
  → Viết lại meeting minutes theo hướng dẫn
  → Làm rõ 1 requirement chưa rõ, cập nhật SRS
```

### QA mới
```
Ưu tiên đọc:
  1. SRS + Acceptance Criteria
  2. Test Plan
  3. Test cases đã có
  4. Bug report gần nhất (hiểu loại lỗi thường gặp)

Việc đầu tiên:
  → Chạy lại test case cũ trên module đơn giản nhất
  → Tìm hiểu môi trường test, data test
  → Viết thêm test case cho module đang làm
```

---

## Knowledge Transfer khi có người nghỉ việc

**Phải làm trong 2 tuần cuối trước khi người nghỉ rời đi:**

```
□ Viết "brain dump" document:
    - Những quyết định kỹ thuật không có trong tài liệu
    - Những workaround, quirk của hệ thống
    - Contact của bên thứ ba đang tích hợp
    - Những task đang dở dang và trạng thái

□ Pair programming với người thay thế ≥ 3 ngày

□ Handover session 2 giờ:
    - Walk through toàn bộ code họ viết
    - Giải thích những chỗ phức tạp
    - Demo quy trình deploy

□ Update tài liệu kỹ thuật còn thiếu

□ Revoke tất cả access sau ngày cuối làm việc
```
