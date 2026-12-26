# Hướng dẫn: Git Workflow & Code Review

## 1. Quy trình nhánh Git phổ biến

### Mô hình 1: GitHub Flow / Trunk-Based (Khuyên dùng cho Agile / Web / Startup)
- Chỉ có 1 nhánh chính là `main` (luôn ở trạng thái sẵn sàng deploy).
- Khi làm tính năng mới hoặc sửa bug:
  1. Tạo nhánh mới từ `main`: `feat/ten-tinh-nang` hoặc `fix/ten-loi`.
  2. Code và commit trên nhánh đó.
  3. Tạo **Pull Request (PR)** / **Merge Request (MR)** vào `main`.
  4. Chạy CI tự động (Lint + Unit Test) + ít nhất 1 người review code.
  5. Merge vào `main` và xóa nhánh phụ.

### Mô hình 2: Git Flow (Phù hợp Mobile App / Phần mềm đóng gói theo phiên bản)
- `main`: Code đang chạy trên Production.
- `develop`: Nhánh tích hợp các tính năng đang phát triển.
- `release/v1.x`: Nhánh chuẩn bị phát hành (chỉ sửa bug, không thêm tính năng).
- `hotfix/...`: Nhánh tách trực tiếp từ `main` để vá lỗi khẩn cấp trên Production.

---

## 2. Chuẩn viết Commit (Conventional Commits)
Giúp lịch sử Git sạch sẽ và tự động sinh Release Notes:
- `feat: thêm chức năng đăng nhập bằng Google` (Tính năng mới)
- `fix: sửa lỗi tính sai thuế VAT khi giảm giá` (Sửa lỗi)
- `docs: cập nhật hướng dẫn cài đặt trong README` (Tài liệu)
- `refactor: tách logic xử lý thanh toán ra service riêng` (Tối ưu code, không đổi hành vi)
- `chore: cập nhật thư viện axios lên v1.6` (Việc lặt vặt, cấu hình)

---

## 3. Quy tắc tạo & Review Pull Request (PR)

### Cho người tạo PR (Author)
- **PR nhỏ gọn:** Lý tưởng dưới 300–400 dòng code. PR quá to người review sẽ ngại đọc kỹ.
- **Mô tả rõ ràng:** Làm gì? Tại sao? Đính kèm ảnh/video nếu có thay đổi UI.
- **Tự review trước:** Đọc lại diff của chính mình, xóa `console.log` / code thừa trước khi gửi.

### Cho người Review (Reviewer)
- **Review code, không công kích cá nhân:** Dùng câu hỏi gợi mở (*"Chỗ này nếu mảng rỗng thì sao nhỉ?"*) thay vì ra lệnh.
- **Tập trung vào:** Logic đúng chưa? Có edge case / lỗ hổng bảo mật không? Code có dễ đọc, dễ bảo trì không? (Các lỗi dấu chấm phẩy, format hãy để ESLint/Prettier lo).
