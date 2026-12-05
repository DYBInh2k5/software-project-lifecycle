# Giai đoạn 7 – Phát triển phần mềm (Development)

## Mục tiêu
Xây dựng phần mềm đúng thiết kế, đúng yêu cầu, đảm bảo chất lượng code và bàn giao cho QA đúng hạn.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| Tech Lead | Phân chia task, review code, giải quyết vấn đề kỹ thuật |
| Backend Developer | Viết API, business logic, database |
| Frontend Developer | Xây dựng giao diện, kết nối API |
| Mobile Developer | Xây dựng app iOS/Android |
| BA | Làm rõ yêu cầu khi Dev có câu hỏi |
| PM | Theo dõi tiến độ, xử lý blocker |
| UI/UX Designer | Hỗ trợ làm rõ thiết kế |

---

## Mô hình phát triển phổ biến

### Agile / Scrum (phổ biến nhất)

```
Sprint 0 (1 tuần): Setup môi trường, kiến trúc, cấu trúc project
Sprint 1 (2 tuần): Module Product + Category + Brand
Sprint 2 (2 tuần): Module Inventory + User/Permission
Sprint 3 (2 tuần): Module Order + Payment
Sprint 4 (2 tuần): Module Promotion + Voucher + Return
Sprint 5 (2 tuần): Module E-Invoice + Report
Sprint 6 (1 tuần): Bug fix, performance, polish
```

**Các sự kiện Scrum:**
| Sự kiện | Tần suất | Thời gian | Mục đích |
|---------|----------|-----------|----------|
| Sprint Planning | Đầu sprint | 2–4 giờ | Chọn task, lên kế hoạch sprint |
| Daily Standup | Hàng ngày | 15 phút | Tiến độ, blocker |
| Sprint Review | Cuối sprint | 1–2 giờ | Demo tính năng |
| Sprint Retrospective | Cuối sprint | 1 giờ | Cải tiến quy trình |
| Backlog Refinement | Giữa sprint | 1 giờ | Làm rõ task tương lai |

---

## Quy trình phát triển một tính năng

### Bước 1 – Nhận task từ Jira

**Dev đọc task và xác nhận:**
```
□ Đọc mô tả yêu cầu
□ Đọc acceptance criteria
□ Xem UI design trên Figma
□ Đọc API spec nếu có
□ Hỏi BA/PM nếu có điểm chưa rõ TRƯỚC KHI bắt đầu code
```

### Bước 2 – Phân tích kỹ thuật

**Backend Dev:**
- Xác định cần tạo/sửa bảng nào trong DB
- Xác định API endpoints cần viết
- Xác định business logic cần xử lý
- Xác định dependencies (module khác cần hoàn thành trước)

**Frontend Dev:**
- Xem Figma design chi tiết
- Xác định components cần tạo
- Xác định API cần gọi
- Xác định state management cần dùng

### Bước 3 – Tạo nhánh Git

```bash
# Naming convention
feature/POS-123-add-product-management
bugfix/POS-456-fix-order-total-calculation
hotfix/POS-789-critical-payment-error

# Quy trình
git checkout develop
git pull origin develop
git checkout -b feature/POS-123-add-product-management
```

**Git branching model:**
```
main          ← Production (chỉ merge từ release)
  └── develop ← Development (merge từ feature branches)
        ├── feature/xxx
        ├── feature/yyy
        └── bugfix/zzz
```

### Bước 4 – Lập trình

**Backend – Ví dụ cấu trúc API tạo sản phẩm:**

```
1. Controller nhận request
   → Validate input (tên, giá, danh mục...)
   → Gọi Service

2. Service xử lý business logic
   → Kiểm tra tên sản phẩm đã tồn tại chưa
   → Xử lý ảnh nếu có
   → Gọi Repository để lưu DB

3. Repository tương tác với DB
   → INSERT INTO products...
   → Return dữ liệu đã tạo

4. Controller trả response
   → 201 Created + dữ liệu sản phẩm
```

**Frontend – Ví dụ component danh sách sản phẩm:**

```
1. Page component mount
   → Gọi API GET /products với filters
   → Hiển thị loading state

2. Nhận response
   → Nếu thành công: render danh sách
   → Nếu lỗi: hiển thị error state

3. Pagination
   → User click trang → gọi API với page mới

4. Tìm kiếm
   → Debounce 300ms → gọi API với từ khóa

5. Xóa sản phẩm
   → Hiển thị confirm dialog
   → Gọi API DELETE
   → Reload danh sách
```

### Bước 5 – Viết Unit Test

**Backend phải test:**
```
- Happy path (trường hợp bình thường)
- Error cases (dữ liệu không hợp lệ, không tìm thấy...)
- Business rules (các điều kiện đặc biệt)
- Edge cases (giá trị biên)

Ví dụ test tạo sản phẩm:
✓ Tạo thành công với dữ liệu hợp lệ
✓ Lỗi khi thiếu tên sản phẩm
✓ Lỗi khi giá âm
✓ Lỗi khi danh mục không tồn tại
✓ Lỗi khi tên sản phẩm đã tồn tại
```

### Bước 6 – Code Review

**Checklist code review:**

```
Functionality:
□ Code làm đúng yêu cầu không?
□ Có xử lý đủ trường hợp không?
□ Business logic có đúng không?

Code Quality:
□ Code có dễ đọc không?
□ Có biến/hàm đặt tên rõ ràng không?
□ Có duplicate code không?
□ Có magic number/string không?

Security:
□ Có validate input không?
□ Có SQL injection risk không?
□ Có lộ thông tin nhạy cảm không?

Performance:
□ Có N+1 query không?
□ Có loop không cần thiết không?
□ Có cần cache không?

Testing:
□ Có unit test không?
□ Test coverage có đủ không?
```

### Bước 7 – Tạo Pull Request / Merge Request

**PR description phải có:**
```
## Mô tả
[Mô tả ngắn gọn tính năng / fix]

## Jira Task
[Link task]

## Thay đổi
- Thêm API POST /products
- Thêm validation cho trường price
- Viết unit test cho ProductService

## Cách test
1. Chạy POST /api/v1/products với body {...}
2. Kiểm tra response trả về 201
3. Kiểm tra database có record mới

## Screenshots (nếu có UI)
[Ảnh chụp màn hình]

## Checklist
□ Self-review đã xong
□ Unit test đã pass
□ Không có conflict
```

### Bước 8 – Deploy lên môi trường Testing

```
Sau khi merge vào develop:
  CI/CD tự động chạy:
  1. Chạy unit tests
  2. Build ứng dụng
  3. Deploy lên môi trường Testing/QA
  4. Thông báo cho QA
```

---

## Quy trình xử lý khi có câu hỏi về yêu cầu

```
Dev gặp trường hợp không rõ:
1. Ghi lại câu hỏi cụ thể
2. Tag BA trong task Jira
3. Nếu blocking: báo PM ngay
4. Trong khi chờ: làm task khác, không đoán mò
5. BA phản hồi → cập nhật tài liệu → Dev tiếp tục
```

---

## Các môi trường

| Môi trường | Mục đích | Người dùng |
|-----------|----------|------------|
| Local | Dev lập trình, debug | Developer |
| Development (DEV) | Tích hợp liên tục | Dev team |
| Testing / QA | QA kiểm thử | QA team |
| Staging | Test giống production | QA + khách hàng |
| Production (PROD) | Hệ thống thực tế | Khách hàng |

---

## Quy tắc Dev KHÔNG được làm

```
✗ Push thẳng vào main/develop không qua PR
✗ Commit code chưa test
✗ Merge PR chưa được review
✗ Deploy lên Production khi chưa được PM cho phép
✗ Thay đổi schema DB trực tiếp trên Production
✗ Hardcode secret key / password trong code
✗ Tự ý thay đổi scope mà không báo PM/BA
```

---

## Công cụ Dev sử dụng

| Công cụ | Mục đích |
|---------|----------|
| VS Code / IntelliJ | IDE lập trình |
| Git + GitHub/GitLab | Version control |
| Postman / Insomnia | Test API |
| Docker | Local environment |
| Figma | Xem thiết kế UI |
| Jira | Quản lý task |
| Swagger UI | Xem và test API docs |
| DBeaver / TablePlus | Xem và truy vấn database |
| Slack / Teams | Giao tiếp team |

---

## Tài liệu đầu ra

| Tài liệu | Người tạo |
|----------|-----------|
| Source Code | Developer |
| Unit Test | Developer |
| API Documentation (Swagger) | Backend Dev |
| Database Migration Scripts | Backend Dev |
| Technical Notes (nếu có quyết định kỹ thuật đặc biệt) | Tech Lead |
