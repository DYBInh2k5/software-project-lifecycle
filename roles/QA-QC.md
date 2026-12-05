# Vai trò: QA / QC Engineer

## Tổng quan
**QA (Quality Assurance)** – đảm bảo quy trình phát triển đúng để tránh lỗi.  
**QC (Quality Control)** – kiểm tra sản phẩm thực tế để phát hiện lỗi.  
Trong dự án phần mềm thực tế, 1 người thường làm cả 2.

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc làm |
|-----------|----------|
| Requirement Gathering | Đặt câu hỏi từ góc nhìn tester ngay từ đầu |
| Business Analysis | Review acceptance criteria, hỏi về edge case |
| System Design | Review để xác định testability |
| Development | Viết test case song song Dev |
| Testing | **Chủ lực** – thực hiện kiểm thử |
| UAT | Hỗ trợ khách hàng, theo dõi issue |
| Deployment | Smoke test sau deploy |
| Maintenance | Test bug fix và tính năng mới |

---

## Công việc chi tiết

### 1. Viết Test Plan

```
Nội dung Test Plan:
1. Mục tiêu kiểm thử
2. Phạm vi (In/Out of scope)
3. Môi trường test
4. Các loại test sẽ thực hiện
5. Công cụ sử dụng
6. Nguồn lực (ai test gì, bao nhiêu thời gian)
7. Tiêu chí bắt đầu (Entry Criteria)
8. Tiêu chí kết thúc (Exit Criteria)
9. Rủi ro kiểm thử
```

### 2. Viết Test Case hiệu quả

**Nguyên tắc viết test case tốt:**
```
✓ Mỗi test case test 1 điều cụ thể
✓ Mô tả rõ dữ liệu đầu vào
✓ Kết quả mong đợi phải đo lường được (không mơ hồ)
✓ Cover cả positive và negative cases
✓ Cover boundary values (giá trị biên)
✓ Độc lập với nhau (không phụ thuộc thứ tự)
```

**Boundary Value Analysis:**
```
Ví dụ: trường "Số lượng" phải từ 1 đến 999

Test cases cần:
  - 0 (dưới giới hạn thấp) → Expected: Lỗi
  - 1 (giới hạn thấp)      → Expected: Pass
  - 2 (trong vùng hợp lệ)  → Expected: Pass
  - 998 (trong vùng hợp lệ) → Expected: Pass
  - 999 (giới hạn cao)      → Expected: Pass
  - 1000 (vượt giới hạn)   → Expected: Lỗi
  - -1 (âm)                → Expected: Lỗi
  - 1.5 (số lẻ)            → Expected: Lỗi
  - "abc" (không phải số)  → Expected: Lỗi
```

**Equivalence Partitioning:**
```
Chia dữ liệu thành nhóm, chỉ cần test 1 đại diện mỗi nhóm:
  Nhóm không hợp lệ dưới: < 1
  Nhóm hợp lệ: 1–999
  Nhóm không hợp lệ trên: > 999
```

---

### 3. Thực hiện kiểm thử

**Thứ tự thực hiện:**

```
Bước 1: Smoke Test (5-10 phút)
  Mục đích: Kiểm tra nhanh hệ thống có chạy được không
  Test:
    □ Đăng nhập được
    □ Màn hình chính load được
    □ 3-5 chức năng quan trọng nhất hoạt động
  Nếu smoke test fail → trả về Dev, chưa test tiếp

Bước 2: Functional Testing
  Chạy từng test case theo kế hoạch
  Ghi kết quả: Pass / Fail / Block

Bước 3: Negative Testing
  Test với dữ liệu sai, thiếu, cực đoan
  Mục đích: Tìm lỗi validation, error handling

Bước 4: Integration Testing
  Test luồng liên module:
    Tạo đơn → Thanh toán → Trừ kho → Hóa đơn
  Test tích hợp bên ngoài

Bước 5: Regression Testing
  Sau mỗi lần Dev fix bug:
    Re-test bug đó
    Test các chức năng liên quan

Bước 6: Exploratory Testing
  Test tự do, không theo script
  Thử nghĩ như hacker, người dùng vô tình
  Mục đích: Tìm bug bất ngờ
```

---

### 4. Viết Bug Report chi tiết

**Bug Report tốt:**
```
Tiêu đề: [Module] – Mô tả lỗi ngắn gọn, cụ thể
Ví dụ tốt: "Order – Tổng tiền không cập nhật khi xóa sản phẩm khỏi giỏ"
Ví dụ xấu: "Lỗi tổng tiền"

Steps to Reproduce – phải đủ để DEV tái hiện 100%:
  1. Đăng nhập với tài khoản: test@example.com / 123456
  2. Vào màn hình tạo đơn hàng
  3. Thêm sản phẩm "Bánh mì" (giá 10,000đ)
  4. Thêm sản phẩm "Nước suối" (giá 5,000đ)
  5. Hệ thống hiển thị tổng: 15,000đ
  6. Nhấn icon xóa sản phẩm "Bánh mì"

Expected Result:
  Tổng tiền cập nhật thành 5,000đ

Actual Result:
  Tổng tiền vẫn hiển thị 15,000đ, sản phẩm đã bị xóa nhưng tiền không đổi

Môi trường:
  - URL: https://test.posapp.com
  - Trình duyệt: Chrome 119
  - OS: Windows 11
  - Tài khoản test: cashier@test.com

Attachment:
  - Screen recording [video.mp4]
  - Console log [không có lỗi]
```

---

### 5. Phân loại Bug

**Severity (mức độ nghiêm trọng kỹ thuật):**

| Level | Mô tả | Ví dụ |
|-------|-------|-------|
| Critical | Hệ thống crash, mất dữ liệu, security hole | Lưu đơn hàng lỗi → mất tiền |
| High | Chức năng quan trọng không hoạt động | Không tạo được đơn hàng |
| Medium | Chức năng hoạt động nhưng sai | Tính tổng tiền sai |
| Low | Lỗi nhỏ, không ảnh hưởng chức năng | Chính tả sai, margin lệch 2px |

**Priority (mức độ ưu tiên sửa):**

| Level | Mô tả |
|-------|-------|
| P1 – Urgent | Sửa ngay hôm nay |
| P2 – High | Sửa trong 1-2 ngày |
| P3 – Medium | Sửa trong sprint này |
| P4 – Low | Backlog, sprint sau |

> Severity và Priority thường giống nhau nhưng không phải lúc nào cũng vậy.  
> Ví dụ: Chính tả sai tên công ty (Low severity nhưng có thể High priority vì sắp demo)

---

### 6. Retest và Regression

```
Sau khi Dev báo "Fixed":

1. Retest lỗi đó:
   - Làm đúng steps to reproduce
   - Nếu pass: Close bug
   - Nếu còn lỗi: Reopen với thông tin mới

2. Regression test:
   - Test các chức năng liên quan đến chỗ sửa
   - Đặc biệt khi sửa code core (validation, calculation...)
   - Dùng bộ regression test case chuẩn bị sẵn
```

---

### 7. Performance Testing

**Công cụ: k6, JMeter, Locust**

```javascript
// k6 script test 100 users đồng thời
import http from 'k6/http';
import { check } from 'k6';

export const options = {
  vus: 100,         // 100 users ảo
  duration: '1m',   // chạy trong 1 phút
  thresholds: {
    http_req_duration: ['p(95)<2000'],  // 95% request < 2 giây
    http_req_failed: ['rate<0.01'],     // < 1% request lỗi
  }
};

export default function () {
  const res = http.get('https://staging.posapp.com/api/v1/products');
  check(res, {
    'status is 200': (r) => r.status === 200,
    'response < 2s': (r) => r.timings.duration < 2000,
  });
}
```

---

### 8. Test Báo Cáo Cuối Sprint

```
Test Summary:
  Sprint: Sprint 3
  Giai đoạn: Dev xong → chuyển QA

  Tổng test cases: 87
  Đã chạy: 87 (100%)
    Pass: 74 (85%)
    Fail: 11 (13%)
    Block: 2 (2%)

  Bugs:
    Critical: 0
    High: 2 (đang sửa, deadline hôm nay)
    Medium: 6 (đang sửa)
    Low: 8 (backlog)
    Closed: 23

  Rủi ro:
    - 2 High bugs chưa sửa, có thể delay UAT
    - API MISA chưa ổn định, 3 test case bị block

  Khuyến nghị:
    - Chưa đủ điều kiện chuyển UAT tuần này
    - Dự kiến sẵn sàng: [Date]
```

---

## Tài liệu QA phụ trách

| Tài liệu | Mô tả |
|----------|-------|
| Test Plan | Kế hoạch kiểm thử |
| Test Case | Danh sách test cases |
| Test Script | Script tự động (nếu có) |
| Bug Report | Từng lỗi phát sinh |
| Test Execution Report | Kết quả thực hiện |
| Test Summary Report | Tổng kết từng sprint/giai đoạn |

---

## Kỹ năng QA cần có

```
Hard Skills:
  - Viết test case tốt
  - Hiểu nghiệp vụ (không chỉ nhìn vào UI)
  - Biết dùng DevTools (xem network, console)
  - SQL cơ bản (verify data trong DB)
  - API testing với Postman
  - Hiểu cơ bản HTML, HTTP để debug

Soft Skills:
  - Tư duy tìm lỗi (không phải chứng minh đúng mà tìm sai)
  - Mô tả lỗi rõ ràng
  - Kiên nhẫn với quy trình
  - Giao tiếp tốt với Dev khi báo lỗi
```
