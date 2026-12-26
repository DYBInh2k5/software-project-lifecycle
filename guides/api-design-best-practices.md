# Hướng dẫn: API Design & Integration Best Practices

Tài liệu này giúp **Backend, Frontend, Mobile, QA và BA** nói chung một ngôn ngữ khi thiết kế, tích hợp và kiểm thử API.

---

## 1. Quy ước đặt tên RESTful API chuẩn
Dùng **danh từ số nhiều** cho tài nguyên (Resource), dùng **HTTP Method** để thể hiện hành động (tuyệt đối không nhét động từ như `get`, `create`, `delete` vào URL):

| Hành động | Method & URL chuẩn | Tránh đặt như thế này |
|-----------|--------------------|-----------------------|
| Lấy danh sách đơn hàng | `GET /api/v1/orders` | `GET /api/getOrders` |
| Lấy chi tiết 1 đơn | `GET /api/v1/orders/123` | `GET /api/orderDetail?id=123` |
| Tạo đơn hàng mới | `POST /api/v1/orders` | `POST /api/createOrder` |
| Cập nhật 1 phần đơn | `PATCH /api/v1/orders/123` | `POST /api/updateOrder/123` |
| Xóa đơn hàng | `DELETE /api/v1/orders/123` | `GET /api/deleteOrder/123` |

**Versioning:** Luôn gắn phiên bản `/api/v1/...` ngay từ đầu để sau này nâng cấp `/api/v2/...` mà không làm sập App Mobile cũ của khách hàng chưa kịp cập nhật.

---

## 2. HTTP Status Codes cần nắm vững
| Mã | Ý nghĩa | Khi nào Backend trả về & Frontend/QA cần kiểm tra? |
|----|---------|----------------------------------------------------|
| **200 OK** | Thành công | GET, PUT, PATCH, DELETE thành công |
| **201 Created** | Tạo mới thành công | POST tạo bản ghi mới thành công |
| **400 Bad Request** | Lỗi dữ liệu đầu vào | Thiếu trường bắt buộc, sai định dạng email/SĐT, số âm |
| **401 Unauthorized** | Chưa xác thực | Chưa đăng nhập, thiếu Token hoặc Token đã hết hạn → FE tự đẩy ra trang Login hoặc gọi Refresh Token |
| **403 Forbidden** | Không có quyền | Đã đăng nhập nhưng không đủ quyền (vd: User thường gọi API của Admin) |
| **404 Not Found** | Không tìm thấy | ID sản phẩm/đơn hàng không tồn tại hoặc đã bị xóa |
| **409 Conflict** | Xung đột dữ liệu | Trùng Email/Username khi đăng ký, hoặc hết hàng khi bấm thanh toán |
| **429 Too Many Requests** | Gửi quá nhiều request | Bị chặn bởi Rate Limiting (chống spam/DDoS) |
| **500 Internal Server Error** | Lỗi hệ thống | Lỗi code Backend (NullPointer/Exception) hoặc sập DB → **Bug nghiêm trọng cần báo Backend ngay** |

---

## 3. Phân trang (Pagination), Lọc & Sắp xếp
- **Luôn phân trang** cho mọi API trả về danh sách để tránh làm treo trình duyệt/server khi dữ liệu lên tới hàng chục nghìn dòng:
  `GET /api/v1/products?page=1&limit=20&category=laptop&sort=-created_at`
- **Response mẫu cho danh sách có phân trang:**
```json
{
  "data": [ ... ],
  "meta": {
    "page": 1,
    "limit": 20,
    "total_items": 145,
    "total_pages": 8
  }
}
```

---

## 4. Chuẩn Response lỗi & Idempotency
- **Format lỗi thống nhất** để Frontend và Mobile dễ bắt lỗi và hiển thị thông báo chính xác:
```json
{
  "error": {
    "code": "INSUFFICIENT_STOCK",
    "message": "Sản phẩm chỉ còn 2 chiếc trong kho",
    "details": [
      { "field": "quantity", "issue": "exceeds_available_stock" }
    ]
  }
}
```
- **Idempotency (Chống tạo trùng khi mạng lag):** Với các API quan trọng như *Thanh toán (Payment)* hoặc *Tạo đơn hàng*, gửi kèm `Idempotency-Key` trong Header để nếu user bấm đúp nút "Thanh toán" 2 lần, hệ thống chỉ trừ tiền **1 lần duy nhất**.
