# Bug Report Template

---

## Thông tin chung

| Trường | Nội dung |
|--------|----------|
| **Bug ID** | BUG-[XXX] |
| **Tiêu đề** | [Module] – [Mô tả lỗi ngắn gọn, cụ thể] |
| **Module** | [Tên module] |
| **Chức năng** | [Tên chức năng] |
| **Môi trường** | Development / Testing / Staging / Production |
| **URL** | [URL nơi xảy ra lỗi] |
| **Build/Version** | [v1.0.0] |
| **Ngày phát hiện** | DD/MM/YYYY |
| **Người phát hiện** | [Tên QA/User] |

---

## Phân loại

| Trường | Giá trị |
|--------|---------|
| **Severity** | ☐ Critical  ☐ High  ☐ Medium  ☐ Low |
| **Priority** | ☐ P1-Urgent  ☐ P2-High  ☐ P3-Medium  ☐ P4-Low |
| **Loại lỗi** | ☐ Functional  ☐ UI  ☐ Performance  ☐ Security  ☐ Data |
| **Assign cho** | [Tên Dev] |

---

## Môi trường test

```
OS: [Windows 11 / macOS 14 / Ubuntu 22]
Trình duyệt: [Chrome 119 / Firefox 120]
Độ phân giải: [1920x1080]
Tài khoản test: [email@test.com]
Dữ liệu test: [Mô tả dữ liệu dùng để test]
```

---

## Steps to Reproduce

> Phải đủ chi tiết để Dev tái hiện 100%.

```
1. [Bước 1]
2. [Bước 2]
3. [Bước 3]
4. [Tiếp tục...]
```

---

## Kết quả

**Expected Result (Kết quả mong đợi):**
```
[Mô tả hệ thống nên làm gì]
```

**Actual Result (Kết quả thực tế):**
```
[Mô tả hệ thống thực tế đang làm gì]
```

---

## Đính kèm

- [ ] Screenshot / Screen recording
- [ ] Console log (F12 → Console)
- [ ] Network request/response (F12 → Network)
- [ ] Log file server
- [ ] Dữ liệu test

---

## Ghi chú thêm

```
[Thông tin bổ sung, giả thuyết nguyên nhân, context...]
```

---

## Vòng đời Bug

| Trạng thái | Người thực hiện | Ngày |
|-----------|----------------|------|
| Open | [QA] | |
| In Progress | [Dev] | |
| Fixed | [Dev] | |
| Retest | [QA] | |
| Closed / Reopen | [QA] | |

---

## Mức độ Severity – Hướng dẫn

| Mức | Mô tả | Ví dụ |
|-----|-------|-------|
| Critical | Hệ thống crash, mất dữ liệu, bảo mật | Lưu đơn lỗi → mất tiền khách |
| High | Chức năng quan trọng không hoạt động | Không tạo được đơn hàng |
| Medium | Chức năng hoạt động nhưng sai | Tính tổng tiền sai |
| Low | Lỗi nhỏ, không ảnh hưởng chức năng | Chính tả sai, layout lệch |
