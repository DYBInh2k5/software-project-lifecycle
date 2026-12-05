# Change Request (CR) Template

---

## Thông tin chung

| Trường | Nội dung |
|--------|----------|
| **CR ID** | CR-[XXX] |
| **Tên yêu cầu** | [Mô tả ngắn gọn thay đổi] |
| **Dự án** | [Tên dự án] |
| **Người yêu cầu** | [Tên + vai trò] |
| **Ngày yêu cầu** | DD/MM/YYYY |
| **Module ảnh hưởng** | [Danh sách module] |
| **Trạng thái** | Pending / Approved / Rejected / On Hold |

---

## Mô tả yêu cầu thay đổi

**Yêu cầu hiện tại (As-Is):**
```
[Mô tả chức năng/hành vi hiện tại]
```

**Yêu cầu mong muốn (To-Be):**
```
[Mô tả chức năng/hành vi sau khi thay đổi]
```

**Lý do thay đổi:**
```
[Tại sao cần thay đổi? Business justification]
```

---

## Đánh giá tác động (Impact Assessment)

**BA đánh giá:**

| Module | Tác động | Chi tiết |
|--------|----------|----------|
| [Module 1] | High / Medium / Low | [Mô tả] |
| [Module 2] | High / Medium / Low | [Mô tả] |

**Có ảnh hưởng đến:**
- [ ] Database schema
- [ ] API
- [ ] UI/UX
- [ ] Tài liệu (SRS, User Manual)
- [ ] Test case
- [ ] Tích hợp bên ngoài

---

## Ước lượng (PM/Tech Lead)

| Hạng mục | Thời gian ước tính | Chi phí ước tính |
|----------|-------------------|-----------------|
| BA Analysis | [X ngày] | [Y triệu] |
| Design | [X ngày] | [Y triệu] |
| Development | [X ngày] | [Y triệu] |
| Testing | [X ngày] | [Y triệu] |
| **Tổng** | **[X ngày]** | **[Y triệu]** |

**Ảnh hưởng đến timeline:**
```
Dự kiến delay: [X ngày]
Milestone bị ảnh hưởng: [Tên milestone]
Timeline mới: [Date]
```

---

## Quyết định

| Quyết định | Người phê duyệt | Ngày | Ghi chú |
|-----------|----------------|------|---------|
| ☐ Approved | | | |
| ☐ Rejected | | | |
| ☐ On Hold | | | |

**Lý do từ chối / hoãn (nếu có):**
```
[Lý do]
```

---

## Triển khai (nếu được Approved)

| Hạng mục | Người thực hiện | Deadline |
|----------|----------------|---------|
| Cập nhật SRS | BA | |
| Design | Designer | |
| Development | Dev | |
| Testing | QA | |
| Deploy | DevOps | |

---

## Lịch sử

| Ngày | Người | Hành động | Ghi chú |
|------|-------|-----------|---------|
| | | Tạo CR | |
| | | Review | |
| | | Phê duyệt / Từ chối | |
