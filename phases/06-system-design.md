# Giai đoạn 6 – Thiết kế hệ thống (System Design)

## Mục tiêu
Chuyển yêu cầu nghiệp vụ thành bản thiết kế kỹ thuật đầy đủ để Dev có thể lập trình mà không cần đoán mò.

---

## Ai tham gia?

| Vai trò | Trách nhiệm |
|---------|-------------|
| Solution Architect / Tech Lead | Thiết kế kiến trúc, database, API |
| UI/UX Designer | Thiết kế giao diện |
| BA | Xác nhận thiết kế đúng nghiệp vụ |
| PM | Theo dõi tiến độ, kiểm soát phạm vi |
| Backend Dev | Góp ý thiết kế database, API |
| Frontend Dev | Góp ý thiết kế UI/UX |
| Customer | Duyệt thiết kế giao diện |

---

## 6.1 – UI/UX Design (Thiết kế giao diện)

### Quy trình thiết kế

**Bước 1: User Flow**
- Vẽ luồng người dùng di chuyển qua các màn hình
- Xác định entry point và exit point
- Map với Use Case từ BA

**Bước 2: Wireframe (khung xương)**
- Bố cục trang, vị trí các thành phần
- Không có màu sắc, chỉ có hình khối
- Mục đích: xác nhận bố cục và luồng

**Bước 3: UI Design (thiết kế chi tiết)**
- Màu sắc, typography, icon
- Responsive (desktop, tablet, mobile)
- Trạng thái của các phần tử (hover, active, disabled, error)
- Loading states, empty states, error states

**Bước 4: Prototype**
- Liên kết các màn hình thành luồng có thể click
- Demo cho khách hàng để xác nhận

**Bước 5: Design System**
- Thư viện component dùng chung
- Color palette, typography scale
- Component: Button, Input, Modal, Table, Card...

### Những màn hình cần thiết kế (ví dụ hệ thống POS)

```
Authentication:
  - Đăng nhập
  - Đổi mật khẩu

Dashboard:
  - Tổng quan doanh thu
  - Thống kê nhanh

POS Screen:
  - Màn hình bán hàng chính
  - Giỏ hàng
  - Thanh toán
  - Màn hình phụ (secondary screen)

Product:
  - Danh sách sản phẩm
  - Tạo/sửa sản phẩm
  - Chi tiết sản phẩm

Inventory:
  - Tồn kho hiện tại
  - Phiếu nhập kho
  - Phiếu xuất kho
  - Lịch sử nhập/xuất

Order:
  - Danh sách đơn hàng
  - Chi tiết đơn hàng
  - Hủy đơn

Promotion:
  - Danh sách chương trình KM
  - Tạo/sửa KM
  - Quản lý voucher

Report:
  - Báo cáo doanh thu theo ngày/tuần/tháng
  - Báo cáo tồn kho
  - Báo cáo bán chạy

User & Permission:
  - Danh sách user
  - Phân quyền
```

---

## 6.2 – System Architecture (Kiến trúc hệ thống)

### Mô hình kiến trúc phổ biến

**Monolith (đơn khối):**
```
Client (Browser/App)
        ↓
   Web Server
        ↓
  Application Server (toàn bộ logic)
        ↓
    Database
```
Phù hợp dự án nhỏ–vừa, đội nhỏ, triển khai đơn giản.

**Microservices:**
```
Client
   ↓
API Gateway
   ├── Auth Service
   ├── Product Service
   ├── Order Service
   ├── Payment Service
   └── Notification Service
         ↓ (mỗi service có DB riêng)
```
Phù hợp hệ thống lớn, nhiều team, cần scale độc lập.

**Layered Architecture (phổ biến trong dự án vừa):**
```
Presentation Layer (Frontend / API)
         ↓
Application Layer (Business Logic)
         ↓
Domain Layer (Entities, Rules)
         ↓
Infrastructure Layer (DB, External API, Cache)
```

### Tech Stack – những gì cần quyết định

| Thành phần | Lựa chọn ví dụ |
|-----------|---------------|
| Frontend | React, Vue, Angular, Next.js |
| Backend | Node.js, .NET, Java Spring, Django |
| Database | PostgreSQL, MySQL, MongoDB |
| Cache | Redis |
| Message Queue | RabbitMQ, Kafka |
| Cloud | AWS, Azure, GCP, DigitalOcean |
| Container | Docker, Kubernetes |
| CI/CD | GitLab CI, GitHub Actions, Jenkins |
| Auth | JWT, OAuth2, Keycloak |

---

## 6.3 – Database Design (Thiết kế cơ sở dữ liệu)

### Quy trình thiết kế DB

**Bước 1: Xác định các Entity (thực thể)**
- Product, Category, Brand
- Order, OrderItem
- Customer
- Payment, PaymentMethod
- Promotion, Voucher
- Return, ReturnItem
- Invoice
- User, Role, Permission

**Bước 2: Xác định quan hệ**
```
Product → Category (nhiều-1)
Product → Brand (nhiều-1)
Order → Customer (nhiều-1)
Order → OrderItem (1-nhiều)
OrderItem → Product (nhiều-1)
Order → Payment (1-nhiều)
Return → Order (nhiều-1)
Invoice → Order (1-1)
User → Role (nhiều-nhiều)
Role → Permission (nhiều-nhiều)
```

**Bước 3: Thiết kế chi tiết từng bảng**

Ví dụ bảng `orders`:
```sql
CREATE TABLE orders (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    code        VARCHAR(20) UNIQUE NOT NULL,  -- VD: ORD-20240101-001
    customer_id UUID REFERENCES customers(id),
    store_id    UUID REFERENCES stores(id) NOT NULL,
    cashier_id  UUID REFERENCES users(id) NOT NULL,
    status      VARCHAR(20) NOT NULL,  -- pending, completed, cancelled
    subtotal    DECIMAL(15,2) NOT NULL,
    discount    DECIMAL(15,2) DEFAULT 0,
    total       DECIMAL(15,2) NOT NULL,
    note        TEXT,
    created_at  TIMESTAMPTZ DEFAULT NOW(),
    updated_at  TIMESTAMPTZ DEFAULT NOW(),
    deleted_at  TIMESTAMPTZ  -- soft delete
);
```

Ví dụ bảng `order_items`:
```sql
CREATE TABLE order_items (
    id          UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    order_id    UUID REFERENCES orders(id) NOT NULL,
    product_id  UUID REFERENCES products(id) NOT NULL,
    sku         VARCHAR(50),
    name        VARCHAR(255) NOT NULL,  -- lưu tên tại thời điểm bán
    price       DECIMAL(15,2) NOT NULL,
    quantity    INTEGER NOT NULL,
    discount    DECIMAL(15,2) DEFAULT 0,
    total       DECIMAL(15,2) NOT NULL
);
```

**Lưu ý quan trọng khi thiết kế DB:**
```
✓ Luôn dùng UUID thay INT cho primary key (tránh đoán ID, dễ merge data)
✓ Soft delete (deleted_at) thay vì xóa cứng
✓ Lưu tên/giá sản phẩm vào order_items (tránh thay đổi sau làm sai lịch sử)
✓ Thêm created_at, updated_at cho mọi bảng
✓ Index cho các cột tìm kiếm thường xuyên
✓ Không lưu logic trong DB (trigger phức tạp) – xử lý ở application layer
```

---

## 6.4 – API Design (Thiết kế API)

### Quy tắc đặt tên REST API

```
GET    /api/v1/products          → Lấy danh sách sản phẩm
GET    /api/v1/products/:id      → Lấy chi tiết sản phẩm
POST   /api/v1/products          → Tạo sản phẩm mới
PUT    /api/v1/products/:id      → Cập nhật toàn bộ
PATCH  /api/v1/products/:id      → Cập nhật một phần
DELETE /api/v1/products/:id      → Xóa sản phẩm (soft delete)
```

### Format response chuẩn

```json
// Success
{
  "success": true,
  "data": { ... },
  "message": "Tạo sản phẩm thành công",
  "meta": {
    "page": 1,
    "limit": 20,
    "total": 150
  }
}

// Error
{
  "success": false,
  "error": {
    "code": "PRODUCT_NOT_FOUND",
    "message": "Không tìm thấy sản phẩm",
    "details": []
  }
}
```

### Authentication & Authorization

```
Luồng:
1. Client gửi POST /auth/login với username + password
2. Server trả về access_token (JWT, hạn 1h) + refresh_token (7 ngày)
3. Client gửi mọi request với header: Authorization: Bearer <access_token>
4. Server verify token, lấy user_id và roles
5. Server kiểm tra permission của role
6. Khi access_token hết hạn → dùng refresh_token để lấy token mới
```

### API Documentation

Dùng **Swagger / OpenAPI** để tạo tài liệu API tự động:

```yaml
openapi: 3.0.0
paths:
  /api/v1/products:
    get:
      summary: Lấy danh sách sản phẩm
      parameters:
        - name: page
          in: query
          schema:
            type: integer
        - name: limit
          in: query
          schema:
            type: integer
        - name: search
          in: query
          schema:
            type: string
      responses:
        '200':
          description: Thành công
```

---

## 6.5 – Security Design

| Hạng mục | Yêu cầu |
|----------|---------|
| Authentication | JWT + Refresh Token, bcrypt password |
| Authorization | RBAC (Role-Based Access Control) |
| Input Validation | Validate tất cả input, chống XSS, SQL Injection |
| HTTPS | Bắt buộc SSL/TLS |
| Rate Limiting | Giới hạn request để chống brute force |
| Audit Log | Ghi lại mọi hành động quan trọng |
| Data Encryption | Mã hóa dữ liệu nhạy cảm |
| Backup | Backup DB hàng ngày |

---

## Tài liệu đầu ra

| Tài liệu | Người tạo |
|----------|-----------|
| Wireframe | UI/UX |
| UI Design (Figma) | UI/UX |
| Design System | UI/UX |
| Architecture Diagram | Tech Lead |
| Database Schema | Tech Lead / Backend |
| API Design Document | Tech Lead / Backend |
| Security Design | Tech Lead |
| Deployment Architecture | DevOps |

---

## Checklist trước khi kết thúc giai đoạn

```
□ UI Design đã được khách hàng approve
□ Kiến trúc hệ thống đã được team kỹ thuật đồng thuận
□ Database schema đã được review
□ API endpoints đã được liệt kê đầy đủ
□ Phương thức authentication/authorization đã xác định
□ Tech stack đã được quyết định
□ Dev đã đọc và hiểu thiết kế
□ Không có câu hỏi kỹ thuật nào còn treo
```
