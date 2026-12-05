# Giai đoạn 8 – Kiểm thử phần mềm (Testing / QA)

## Mục tiêu
Đảm bảo phần mềm hoạt động đúng yêu cầu, không có lỗi nghiêm trọng trước khi bàn giao cho khách hàng nghiệm thu.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| QA Engineer | Lập kế hoạch, viết test case, kiểm thử, báo cáo lỗi |
| Developer | Sửa lỗi, hỗ trợ QA khi cần |
| BA | Làm rõ yêu cầu khi QA có thắc mắc |
| PM | Theo dõi tiến độ testing, quyết định chuyển UAT |

---

## Các loại kiểm thử

| Loại | Mục đích | Người thực hiện |
|------|----------|----------------|
| Unit Testing | Kiểm tra logic từng hàm, class | Dev |
| Integration Testing | Kiểm tra các module kết nối | Dev / QA |
| Functional Testing | Kiểm tra tính năng đúng spec | QA |
| UI Testing | Kiểm tra giao diện, layout | QA |
| Regression Testing | Kiểm tra tính năng cũ sau khi sửa | QA |
| Performance Testing | Kiểm tra tốc độ, tải | QA / DevOps |
| Security Testing | Kiểm tra bảo mật | QA / Security |
| Compatibility Testing | Kiểm tra trình duyệt, thiết bị | QA |
| UAT | Khách hàng xác nhận | Customer |

---

## Quy trình kiểm thử chi tiết

### Bước 1 – Lập kế hoạch kiểm thử (Test Plan)

**QA viết Test Plan gồm:**
```
1. Phạm vi kiểm thử
   - Module nào được test
   - Module nào không test (Out of Scope)
   - Môi trường test

2. Chiến lược test
   - Loại test sẽ thực hiện
   - Ưu tiên module

3. Tiêu chí bắt đầu test (Entry Criteria)
   - Dev đã hoàn thành chức năng
   - Deploy lên môi trường test thành công
   - Smoke test pass

4. Tiêu chí kết thúc test (Exit Criteria)
   - Tất cả test case đã chạy
   - Không còn lỗi Critical hoặc High chưa xử lý
   - Regression test pass

5. Rủi ro
   - Thiếu dữ liệu test
   - Môi trường không ổn định
```

### Bước 2 – Viết Test Case

**Với mỗi chức năng, QA viết test case:**

**Template Test Case:**
```
Test Case ID: TC-ORDER-001
Module: Order Management
Chức năng: Tạo đơn hàng
Mô tả: Tạo đơn hàng thành công với 1 sản phẩm
Pre-condition: Đã đăng nhập, có sản phẩm còn hàng
Test Data:
  - Sản phẩm: Bánh mì (SL: 5)
  - Khách hàng: Nguyễn Văn A
  - Phương thức TT: Tiền mặt

Bước thực hiện:
  1. Click "Tạo đơn hàng mới"
  2. Tìm kiếm và chọn sản phẩm "Bánh mì"
  3. Nhập số lượng = 2
  4. Chọn khách hàng "Nguyễn Văn A"
  5. Chọn thanh toán "Tiền mặt"
  6. Click "Thanh toán"

Kết quả mong đợi:
  - Đơn hàng được tạo thành công
  - Mã đơn hàng hiển thị
  - Tồn kho sản phẩm giảm 2
  - Đơn hàng xuất hiện trong danh sách
  - Có thể in hóa đơn

Kết quả thực tế: [điền khi test]
Trạng thái: Pass / Fail
Ghi chú: [ghi nếu có]
```

**Ví dụ bộ test case cho module Order:**

| TC ID | Mô tả | Loại | Độ ưu tiên |
|-------|-------|------|------------|
| TC-ORD-001 | Tạo đơn hàng bình thường | Positive | High |
| TC-ORD-002 | Tạo đơn không chọn sản phẩm | Negative | High |
| TC-ORD-003 | Tạo đơn số lượng = 0 | Negative | High |
| TC-ORD-004 | Tạo đơn khi hết hàng | Negative | High |
| TC-ORD-005 | Áp dụng voucher hợp lệ | Positive | Medium |
| TC-ORD-006 | Áp dụng voucher hết hạn | Negative | Medium |
| TC-ORD-007 | Thanh toán nhiều phương thức | Positive | Medium |
| TC-ORD-008 | Hủy đơn chưa thanh toán | Positive | High |
| TC-ORD-009 | Hủy đơn đã thanh toán | Positive | High |
| TC-ORD-010 | Kiểm tra cập nhật tồn kho sau bán | Positive | High |

---

### Bước 3 – Thực hiện kiểm thử

**QA thực hiện theo thứ tự:**

```
1. Smoke Test
   → Test nhanh 5–10 tính năng quan trọng nhất
   → Nếu pass: tiếp tục test đầy đủ
   → Nếu fail nhiều: trả về Dev sửa, chưa test tiếp

2. Functional Testing
   → Chạy từng test case theo kế hoạch
   → Ghi kết quả pass/fail
   → Tạo bug report cho mỗi lỗi

3. Integration Testing
   → Test luồng liên module (VD: tạo đơn → trừ kho → tạo hóa đơn)
   → Test tích hợp bên ngoài (MISA, VNPay...)

4. Regression Testing
   → Sau mỗi lần Dev sửa bug, chạy lại test case liên quan
   → Đảm bảo sửa chỗ này không phá chỗ khác

5. Exploratory Testing
   → Test tự do, không theo script
   → Mục đích: tìm bug ẩn không theo kịch bản

6. Performance Testing (nếu có yêu cầu)
   → Dùng JMeter / k6 để test tải
   → Kiểm tra hệ thống chịu được X user đồng thời
```

---

### Bước 4 – Tạo Bug Report

**Mỗi lỗi phải có Bug Report đầy đủ:**

```
Bug ID: BUG-001
Tiêu đề: Tổng tiền hiển thị sai khi áp voucher giảm %
Module: Order / Payment
Môi trường: Testing
Build/Version: v1.2.3
Test Case: TC-ORD-006

Mức độ nghiêm trọng (Severity): High
  - Critical: Hệ thống crash, mất dữ liệu
  - High: Chức năng quan trọng không hoạt động
  - Medium: Chức năng hoạt động nhưng sai
  - Low: Lỗi giao diện, chính tả

Mức độ ưu tiên (Priority): High
  - P1: Sửa ngay hôm nay
  - P2: Sửa trong sprint này
  - P3: Sửa sprint sau
  - P4: Có thể defer

Các bước tái hiện:
  1. Tạo đơn hàng với sản phẩm 100.000đ
  2. Nhập voucher SALE10 (giảm 10%)
  3. Click "Áp dụng"
  4. Quan sát tổng tiền

Kết quả mong đợi:
  Tổng tiền = 90.000đ

Kết quả thực tế:
  Tổng tiền vẫn hiển thị 100.000đ, voucher hiện "Đã áp dụng" nhưng không giảm giá

Đính kèm:
  - Screenshot lỗi
  - Video tái hiện (nếu cần)
  - Console log / Network request

Người phát hiện: [Tên QA]
Ngày phát hiện: [Date]
Người được assign: [Tên Dev]
Trạng thái: Open
```

---

### Bước 5 – Theo dõi vòng đời bug

```
Trạng thái bug:
Open → In Progress → Fixed → Retest → Closed
                           ↓
                      Reopen (nếu còn lỗi)
```

| Trạng thái | Nghĩa | Người xử lý |
|-----------|-------|-------------|
| Open | Mới tạo | QA |
| In Progress | Dev đang sửa | Dev |
| Fixed | Dev đã sửa, chờ retest | Dev → QA |
| Retest | QA kiểm tra lại | QA |
| Closed | Bug đã fix hoàn toàn | QA |
| Reopen | Bug chưa fix đúng | QA |
| Won't Fix | Không sửa (by design hoặc out of scope) | PM quyết định |
| Deferred | Hoãn sang sau | PM quyết định |

---

### Bước 6 – Báo cáo tiến độ testing

**QA báo cáo PM hàng ngày / cuối sprint:**

```
Test Summary Report:

Tổng test case: 150
Đã chạy: 120 (80%)
Pass: 100
Fail: 20
Block: 5 (do môi trường hoặc phụ thuộc)

Bug Summary:
Critical: 0
High: 3 (đang sửa)
Medium: 8 (đang sửa)
Low: 12 (backlog)
Closed: 45

Rủi ro:
- 3 lỗi High chưa được sửa, cần ưu tiên trước UAT
```

---

## Tiêu chí để chuyển sang UAT

**PM quyết định dựa trên:**

```
✓ 100% test case đã chạy
✓ Tất cả lỗi Critical đã đóng
✓ ≥ 90% lỗi High đã đóng
✓ Lỗi Medium chấp nhận được với plan sửa rõ ràng
✓ Regression test đã pass
✓ Performance test pass (nếu có yêu cầu)
✓ Khách hàng đồng ý chuyển sang UAT
```

---

## Tài liệu đầu ra

| Tài liệu | Nội dung |
|----------|----------|
| Test Plan | Kế hoạch kiểm thử |
| Test Case | Danh sách test cases |
| Bug Report | Từng lỗi phát sinh |
| Test Summary Report | Tổng kết testing |
| Test Execution Report | Kết quả từng test case |
