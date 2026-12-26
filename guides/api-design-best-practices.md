# Hướng dẫn: API Design & Integration Best Practices

Tài liệu này giúp **Backend, Frontend, Mobile, QA và BA** nói chung một ngôn ngữ khi thiết kế và kiểm thử API.

---

## 1. Quy ước RESTful API chuẩn
- Dùng **danh từ số nhiều** cho tài nguyên (resource), không dùng động từ trong URL:
  - ✅ `GET /api/v1/users` (Lấy danh sách user)
  - ✅ `POST /api/v1/users` (Tạo user mới)
  - ✅ `GET /api/v1/users/123` (Lấy chi tiết user 123)
  - ✅ `PATCH /api/v1/users/123` (Cập nhật một phần user 123)
  - ✅ `DELETE /api/v1/users/123` (Xóa user 123)
  - ❌ `POST /api/v1/createUser` hoặc `GET /api/v1/getUsers`

---

## 2. HTTP Status Codes cần nhớ
| Mã | Ý nghĩa | Khi nào dùng? |
|----|---------|---------------|
| **200 OK** | Thành công | GET, PUT, PATCH thành công |
| **201 Created** | Tạo mới thành công | POST tạo dữ liệu mới thành công |
| **400 Bad Request** | Lỗi dữ liệu đầu vào | Thiếu trường bắt buộc, sai định dạng email/số |
| **401 Unauthorized** | Chưa đăng nhập | Thiếu Token hoặc Token hết hạn |
| **403 Forbidden** | Không có quyền | Đã đăng nhập nhưng không đủ quyền (vd: User thường vào trang Admin) |
| **404 Not Found** | Không tìm thấy | ID không tồn tại trong hệ thống |
| **409 Conflict** | Xung đột dữ liệu | Trùng email/SĐT khi đăng ký |
| **500 Internal Server Error** | Lỗi hệ thống | Lỗi code Backend hoặc sập Database |

---

## 3. Phân trang (Pagination) & Chuẩn Response lỗi
- **Luôn phân trang** cho API trả về danh sách (ví dụ: `?page=1&limit=20`) để tránh treo app khi dữ liệu lên tới hàng chục nghìn dòng.
- **Format lỗi thống nhất** để Frontend dễ hiển thị thông báo:
```json
{
  "error": {
    "code": "INVALID_INPUT",
    "message": "Email không đúng định dạng",
    "field": "email"
  }
}
```
