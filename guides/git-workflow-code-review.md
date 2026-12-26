# Hướng dẫn: Git Workflow & Code Review

Tài liệu này chuẩn hóa cách cả team dùng Git và Review code để **không bị ghi đè code của nhau**, lịch sử sạch đẹp và giảm thiểu bug trước khi đưa lên môi trường thật.

---

## 1. Quy trình nhánh Git phổ biến

### Mô hình 1: GitHub Flow / Trunk-Based (Khuyên dùng cho Web / Agile / Startup)
- Chỉ có 1 nhánh chính là `main` (luôn ở trạng thái sạch, sẵn sàng deploy bất cứ lúc nào).
- Quy trình làm 1 task:
  1. Cập nhật `main` mới nhất: `git checkout main && git pull`
  2. Tạo nhánh mới từ `main` theo quy chuẩn đặt tên:
     - `feat/login-google` (Tính năng mới)
     - `fix/cart-total-bug` (Sửa lỗi)
     - `hotfix/payment-crash` (Sửa lỗi khẩn cấp trên Production)
     - `chore/upgrade-node-20` (Cấu hình, nâng cấp thư viện)
  3. Code và commit thường xuyên với message rõ ràng.
  4. Push nhánh lên remote và tạo **Pull Request (PR)** / **Merge Request (MR)** vào `main`.
  5. Chờ CI tự động chạy (Lint + Build + Unit Test) và ít nhất **1 người Review & Approve**.
  6. Merge vào `main` (ưu tiên **Squash and Merge** để lịch sử `main` gọn) và xóa nhánh phụ.

### Mô hình 2: Git Flow (Phù hợp Mobile App / Phần mềm phát hành theo phiên bản lớn)
- `main`: Code đang chạy trên Production (mỗi lần release gắn 1 tag `v1.0.0`, `v1.1.0`).
- `develop`: Nhánh tích hợp các tính năng đang phát triển cho bản tiếp theo.
- `feature/*`: Tách từ `develop`, làm xong merge lại vào `develop`.
- `release/v1.x`: Tách từ `develop` khi chuẩn bị phát hành (chỉ sửa bug, không thêm tính năng mới).
- `hotfix/*`: Tách trực tiếp từ `main` để vá lỗi Production, sau đó merge vào **cả `main` và `develop`**.

---

## 2. Chuẩn viết Commit (Conventional Commits)
Giúp đọc hiểu lịch sử dễ dàng và tự động sinh Release Notes:
```
<type>(<scope>): <mô tả ngắn gọn bằng tiếng Anh hoặc Việt>

Ví dụ:
feat(auth): add Google OAuth2 login
fix(order): prevent negative quantity in shopping cart
docs(readme): update local setup instructions
refactor(payment): extract stripe webhook handler into service
test(user): add unit tests for password hashing
chore(deps): bump axios from 1.5.0 to 1.6.2
```

---

## 3. Quy tắc tạo & Review Pull Request (PR)

### Cho người tạo PR (Author)
- **PR nhỏ gọn:** Lý tưởng **dưới 300–400 dòng code**. PR 2,000 dòng khiến người review bị ngợp và dễ lọt bug.
- **Mô tả PR đầy đủ:**
  - *Link ticket Jira/Linear*
  - *Làm gì & Tại sao?*
  - *Ảnh chụp màn hình / Video* (bắt buộc nếu có sửa UI)
  - *Cách test lại*
- **Tự review trước (Self-review):** Mở tab *Files changed* tự đọc lại diff, xóa `console.log`, code comment thừa hoặc biến không dùng trước khi tag đồng đội.

### Cho người Review (Reviewer)
- **Thái độ xây dựng:** Review code, không công kích cá nhân. Dùng câu hỏi gợi mở: *"Chỗ này nếu `user` bị `null` thì có bị crash không nhỉ?"* thay vì *"Viết thế này sai rồi"*.
- **Checklist khi Review:**
  - [ ] Code có giải quyết đúng yêu cầu của ticket không?
  - [ ] Có xử lý các trường hợp biên (Edge cases: mảng rỗng, null, mất mạng, click đúp)?
  - [ ] Có lỗ hổng bảo mật không (SQL Injection, lộ API key, thiếu kiểm tra quyền)?
  - [ ] Có câu query trong vòng lặp (N+1 Query) gây chậm hệ thống không?
  - [ ] Tên biến/hàm có dễ hiểu không? (Lỗi dấu phẩy, khoảng trắng hãy để Prettier/ESLint tự sửa).
