# Test Case Template

**Dự án:** [Tên dự án]  
**Module:** [Tên module]  
**Người tạo:** [Tên QA]  
**Ngày tạo:** DD/MM/YYYY  
**Phiên bản:** 1.0  

---

## Test Case

| Trường | Nội dung |
|--------|----------|
| **Test Case ID** | TC-[MODULE]-[XXX] |
| **Tên test case** | [Mô tả ngắn gọn] |
| **Module** | [Tên module] |
| **Chức năng** | [Tên chức năng] |
| **Loại test** | Positive / Negative / Boundary |
| **Độ ưu tiên** | High / Medium / Low |
| **Liên kết requirement** | REQ-[XXX] |

---

## Pre-conditions (Điều kiện tiên quyết)

```
- [Điều kiện 1: VD: Đã đăng nhập với tài khoản nhân viên bán hàng]
- [Điều kiện 2: VD: Có ít nhất 1 sản phẩm trong hệ thống]
- [Điều kiện 3]
```

## Test Data (Dữ liệu test)

```
- [Dữ liệu 1: VD: Sản phẩm: Bánh mì – giá: 10,000đ – tồn kho: 5]
- [Dữ liệu 2]
```

## Steps (Các bước thực hiện)

| # | Bước thực hiện | Kết quả mong đợi |
|---|----------------|-----------------|
| 1 | [Hành động] | [Hệ thống phản hồi] |
| 2 | [Hành động] | [Hệ thống phản hồi] |
| 3 | [Hành động] | [Hệ thống phản hồi] |
| 4 | [Hành động] | [Hệ thống phản hồi] |

## Post-conditions (Kết quả sau test)

```
- [Trạng thái sau: VD: Đơn hàng được tạo trong DB]
- [Trạng thái sau: VD: Tồn kho giảm đúng số lượng]
```

## Kết quả thực tế

```
Pass / Fail / Block / Skip

[Nếu Fail: mô tả kết quả thực tế]
[Nếu Block: lý do bị block]
```

## Bug Reference

```
[Nếu Fail: BUG-XXX]
```

## Ghi chú

```
[Thông tin bổ sung]
```

---

## Ví dụ điền đầy đủ

| Trường | Nội dung |
|--------|----------|
| **Test Case ID** | TC-ORD-001 |
| **Tên test case** | Tạo đơn hàng thành công – 1 sản phẩm – thanh toán tiền mặt |
| **Module** | Order Management |
| **Chức năng** | Tạo đơn hàng |
| **Loại test** | Positive |
| **Độ ưu tiên** | High |
| **Liên kết requirement** | REQ-ORD-001 |

**Pre-conditions:**
- Đã đăng nhập với tài khoản: cashier@test.com / Password123
- Sản phẩm "Bánh mì" (SKU: BM001) có tồn kho = 10

**Test Data:**
- Sản phẩm: Bánh mì – giá: 10,000đ
- Số lượng: 2
- Phương thức TT: Tiền mặt

**Steps:**

| # | Bước | Kết quả mong đợi |
|---|------|-----------------|
| 1 | Click "Tạo đơn hàng mới" | Màn hình tạo đơn trống hiển thị |
| 2 | Gõ "Bánh mì" vào ô tìm kiếm | Dropdown hiện sản phẩm Bánh mì |
| 3 | Click chọn "Bánh mì" | Sản phẩm thêm vào giỏ, hiện giá 10,000đ |
| 4 | Nhập số lượng = 2 | Tổng tiền cập nhật thành 20,000đ |
| 5 | Click "Tiền mặt" | Phương thức TT được chọn |
| 6 | Click "Thanh toán" | Hiện confirm dialog |
| 7 | Click "Xác nhận" | Đơn hàng tạo thành công, hiện mã đơn |

**Post-conditions:**
- Đơn hàng xuất hiện trong DB với status = "completed"
- Tồn kho "Bánh mì" giảm từ 10 xuống 8
- Có thể tìm thấy đơn trong danh sách đơn hàng
