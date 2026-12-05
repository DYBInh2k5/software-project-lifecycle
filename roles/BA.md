# Vai trò: Business Analyst (BA)

## Tổng quan
BA là người **cầu nối** giữa khách hàng (nghiệp vụ) và đội kỹ thuật (Dev). BA đảm bảo cả hai bên hiểu nhau đúng. BA không cần lập trình nhưng phải hiểu kỹ thuật đủ để đặt câu hỏi đúng và viết tài liệu đủ rõ để Dev không cần đoán.

---

## BA tham gia ở giai đoạn nào?

| Giai đoạn | Việc BA làm |
|-----------|-------------|
| Sales | Hỗ trợ làm rõ yêu cầu kỹ thuật |
| Requirement Gathering | **Chủ lực** – khảo sát và thu thập yêu cầu |
| Business Analysis | **Chủ lực** – phân tích và viết tài liệu |
| Planning | Xác nhận phạm vi, ước lượng thời gian BA |
| Contract | Xác nhận nội dung phạm vi kỹ thuật |
| System Design | Xác nhận thiết kế đúng nghiệp vụ |
| Development | Làm rõ yêu cầu khi Dev hỏi |
| Testing | Hỗ trợ QA hiểu nghiệp vụ, verify test case |
| UAT | Hỗ trợ khách hàng, phân loại issue |
| Handover | Bàn giao tài liệu nghiệp vụ |

---

## Công việc chi tiết của BA

### 1. Thu thập yêu cầu (Requirement Elicitation)

**Kỹ thuật:**
```
Interview (phỏng vấn):
  - Chuẩn bị câu hỏi trước
  - Hỏi mở: "Quy trình hiện tại của anh/chị là gì?"
  - Hỏi đào sâu: "Nếu X xảy ra thì xử lý thế nào?"
  - Hỏi xác nhận: "Vậy là hệ thống cần làm A, đúng không?"
  - Ghi chép tất cả, kể cả ý tưởng chưa rõ

Workshop:
  - Tập hợp nhiều stakeholders cùng lúc
  - Dùng whiteboard để vẽ quy trình
  - Giải quyết mâu thuẫn giữa các bên ngay tại chỗ

Document Analysis:
  - Phân tích file Excel, biểu mẫu, báo cáo đang dùng
  - Hiểu cấu trúc dữ liệu thực tế
  - Tìm business rules ẩn trong công thức Excel
```

**Câu hỏi vàng của BA:**
```
5W1H:
  - Who: Ai sử dụng chức năng này?
  - What: Chức năng này làm gì?
  - When: Khi nào sử dụng?
  - Where: Ở đâu (nền tảng nào)?
  - Why: Tại sao cần chức năng này?
  - How: Thực hiện như thế nào?

Và luôn hỏi:
  - "Nếu X không có / sai / hết / lỗi thì sao?"
  - "Có trường hợp ngoại lệ nào không?"
  - "Quy tắc này áp dụng cho tất cả hay chỉ một số trường hợp?"
```

---

### 2. Viết BRD (Business Requirements Document)

**Cấu trúc BRD:**
```
1. Executive Summary
   - Dự án là gì
   - Vì sao cần làm
   - Lợi ích kỳ vọng

2. Business Context
   - Mô tả doanh nghiệp
   - Vấn đề hiện tại
   - Mục tiêu dự án

3. Stakeholders
   - Danh sách và vai trò

4. Business Requirements
   - Các yêu cầu nghiệp vụ theo module

5. Business Processes
   - Quy trình "as-is" (hiện tại)
   - Quy trình "to-be" (mong muốn)

6. Assumptions & Constraints
   - Giả định
   - Ràng buộc

7. Out of Scope
```

---

### 3. Viết SRS (Software Requirements Specification)

**Cấu trúc SRS:**
```
1. Introduction
   1.1 Purpose
   1.2 Scope
   1.3 Definitions & Abbreviations
   1.4 References

2. System Overview
   2.1 System Description
   2.2 System Architecture (high-level)
   2.3 User Classes

3. Functional Requirements
   [Mỗi module một section]
   3.1 Product Management
     3.1.1 Thêm sản phẩm
     3.1.2 Sửa sản phẩm
     ...

4. Non-Functional Requirements
   4.1 Performance
   4.2 Security
   4.3 Availability
   4.4 Usability

5. External Interface Requirements
   5.1 User Interfaces
   5.2 Hardware Interfaces
   5.3 Software Interfaces (APIs)

6. Constraints
```

---

### 4. Viết Use Case

**Cấu trúc 1 Use Case:**
```
Use Case ID: UC-001
Use Case Name: Tạo đơn hàng
Actor: Nhân viên bán hàng
Description: Nhân viên tạo đơn hàng mới cho khách

Pre-conditions:
  - Nhân viên đã đăng nhập
  - Có ít nhất 1 sản phẩm còn hàng

Basic Flow (Luồng chính):
  1. Nhân viên click "Tạo đơn hàng"
  2. Hệ thống hiển thị màn hình tạo đơn trống
  3. Nhân viên tìm và chọn sản phẩm
  4. Hệ thống thêm sản phẩm vào giỏ, hiển thị tổng tiền
  5. Nhân viên nhập số lượng
  6. Hệ thống cập nhật tổng tiền
  7. Nhân viên chọn phương thức thanh toán
  8. Nhân viên click "Thanh toán"
  9. Hệ thống xác nhận, tạo đơn hàng, trừ tồn kho

Alternate Flows:
  3a. Không tìm thấy sản phẩm:
    → Hệ thống hiển thị "Không có kết quả"
  5a. Số lượng vượt tồn kho và không cho bán âm:
    → Hệ thống hiển thị cảnh báo
  8a. Click "Hủy":
    → Hệ thống xóa đơn, quay về màn hình chờ

Post-conditions:
  - Đơn hàng được lưu với trạng thái Completed
  - Tồn kho được trừ
  - Có thể phát hành hóa đơn

Business Rules:
  BR-001: Không bán khi tồn kho = 0 (trừ khi có quyền bán âm)
  BR-002: Giảm giá thủ công tối đa 20% (vượt cần quyền riêng)
```

---

### 5. Viết User Stories

**Cấu trúc:**
```
As a [loại người dùng],
I want to [hành động cụ thể],
So that [lợi ích / mục đích].

Acceptance Criteria:
  Given [bối cảnh]
  When [hành động]
  Then [kết quả mong đợi]

  Given [bối cảnh khác]
  When [hành động]
  Then [kết quả khác]
```

**Tiêu chí INVEST cho User Story tốt:**
```
I – Independent: Độc lập, không phụ thuộc story khác
N – Negotiable: Có thể thương lượng chi tiết
V – Valuable: Có giá trị cho người dùng
E – Estimable: Ước lượng được
S – Small: Đủ nhỏ để hoàn thành trong 1 sprint
T – Testable: Có thể kiểm thử được
```

---

### 6. Vẽ sơ đồ nghiệp vụ

**Các loại sơ đồ BA cần biết:**

| Loại | Mục đích | Công cụ |
|------|----------|---------|
| Use Case Diagram | Tổng quan hệ thống | draw.io, Lucidchart |
| Activity Diagram | Luồng quy trình | draw.io |
| Sequence Diagram | Thứ tự tương tác | draw.io |
| ERD (Entity Relationship) | Cấu trúc dữ liệu | draw.io, dbdiagram.io |
| Swimlane Diagram | Phân trách nhiệm trong quy trình | draw.io |

---

### 7. Quản lý yêu cầu thay đổi

**BA làm khi có Change Request:**
```
1. Nhận yêu cầu thay đổi
2. Phân tích: có phải thay đổi thật sự không hay là hiểu sai?
3. Nếu là CR thật:
   - Mô tả rõ ràng yêu cầu mới
   - Xác định tác động đến các chức năng liên quan
   - Ước lượng thời gian phân tích thêm
   - Chuyển cho PM để estimate và phê duyệt
4. Nếu được approve:
   - Cập nhật SRS
   - Cập nhật RTM
   - Thông báo cho Dev và QA
```

---

## Tài liệu BA phụ trách

| Tài liệu | Mô tả |
|----------|-------|
| BRD | Yêu cầu nghiệp vụ |
| SRS | Đặc tả phần mềm |
| Use Case Document | Mô tả use case |
| User Story List | Danh sách user stories |
| Process Flow Diagram | Sơ đồ quy trình |
| Acceptance Criteria | Tiêu chí nghiệm thu |
| RTM | Ma trận truy vết yêu cầu |
| Meeting Minutes | Biên bản cuộc họp |
| Glossary | Từ điển thuật ngữ dự án |

---

## BA KHÔNG nên làm

```
✗ Tự quyết định yêu cầu thay vì xác nhận với khách hàng
✗ Viết tài liệu mơ hồ ("dễ sử dụng", "nhanh", "đẹp")
✗ Bỏ qua edge case vì nghĩ "hiếm khi xảy ra"
✗ Chấp nhận yêu cầu chưa được xác nhận bằng văn bản
✗ Thay đổi tài liệu mà không thông báo Dev và QA
✗ Để Dev hỏi câu hỏi về nghiệp vụ trả lời miệng, không cập nhật tài liệu
```

---

## Kỹ năng BA cần có

```
Hard Skills:
  - Viết tài liệu rõ ràng, cấu trúc tốt
  - Vẽ sơ đồ quy trình (draw.io, Lucidchart)
  - Hiểu cơ bản về database, API
  - Dùng Jira, Confluence
  - SQL cơ bản (đọc được data để verify)

Soft Skills:
  - Lắng nghe và đặt câu hỏi đúng
  - Phân tích và tư duy hệ thống
  - Giao tiếp rõ ràng với cả business và tech
  - Quản lý kỳ vọng
  - Kiên nhẫn khi làm rõ yêu cầu phức tạp
```
