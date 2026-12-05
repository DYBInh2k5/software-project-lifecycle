# Vai trò: Solution Architect / Tech Lead

## Tổng quan
**Solution Architect** thiết kế kiến trúc tổng thể hệ thống.  
**Tech Lead** quản lý kỹ thuật trong đội phát triển, đảm bảo chất lượng code và giải quyết vấn đề kỹ thuật phức tạp.  
Trong dự án nhỏ–vừa, 1 người thường kiêm cả 2 vai trò.

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc làm |
|-----------|----------|
| Sales | Đánh giá tính khả thi kỹ thuật |
| Requirement Gathering | Hỏi về ràng buộc kỹ thuật, hiệu năng |
| Business Analysis | Review tài liệu BA về khả năng thực thi |
| Planning | Ước lượng thời gian kỹ thuật |
| System Design | **Chủ lực** – thiết kế toàn bộ kiến trúc |
| Development | Review code, giải quyết vấn đề khó |
| Testing | Hỗ trợ debug lỗi phức tạp |
| Deployment | Giám sát kỹ thuật go-live |
| Maintenance | Tư vấn kỹ thuật cho yêu cầu mới |

---

## Công việc chi tiết

### 1. Thiết kế kiến trúc hệ thống

**Các quyết định kiến trúc quan trọng:**

```
Monolith vs Microservices:
  - Dự án < 5 người, nhỏ-vừa → Monolith (đơn giản hơn)
  - Dự án lớn, nhiều team, cần scale độc lập → Microservices

Synchronous vs Asynchronous:
  - Request-Response bình thường → REST API (sync)
  - Xử lý nặng, không cần trả kết quả ngay → Message Queue (async)
  - Real-time → WebSocket / SSE

Database:
  - Dữ liệu có cấu trúc, quan hệ → PostgreSQL / MySQL
  - Tài liệu linh hoạt → MongoDB
  - Cache, session → Redis
  - Full-text search → Elasticsearch

Caching Strategy:
  - Cache-Aside: App kiểm tra cache trước, miss thì query DB
  - Write-Through: Ghi vào cache và DB cùng lúc
  - TTL phù hợp cho từng loại dữ liệu
```

**Output: Architecture Decision Record (ADR)**
```
# ADR-001: Dùng PostgreSQL thay vì MongoDB

## Status: Accepted

## Context
Hệ thống POS có nhiều quan hệ giữa các entity (order, product, inventory).
Cần đảm bảo tính nhất quán của dữ liệu giao dịch.

## Decision
Sử dụng PostgreSQL.

## Consequences
+ ACID transactions đảm bảo tính nhất quán
+ JOIN queries hiệu quả
+ Hỗ trợ JSON nếu cần linh hoạt
- Schema cứng hơn MongoDB
```

---

### 2. Thiết kế Database Schema

**Quy trình:**
```
1. Xác định entities từ tài liệu BA
2. Xác định quan hệ (1-1, 1-nhiều, nhiều-nhiều)
3. Normalize đến 3NF (tránh dư thừa dữ liệu)
4. Xác định index cho cột tìm kiếm thường xuyên
5. Thiết kế soft delete
6. Thiết kế audit trail nếu cần
7. Review với Backend Dev
```

**Ví dụ thiết kế bảng quan trọng:**
```sql
-- Audit log cho mọi thao tác quan trọng
CREATE TABLE audit_logs (
    id          UUID PRIMARY KEY,
    table_name  VARCHAR(50),
    record_id   UUID,
    action      VARCHAR(10),  -- INSERT, UPDATE, DELETE
    old_values  JSONB,
    new_values  JSONB,
    user_id     UUID REFERENCES users(id),
    ip_address  VARCHAR(45),
    created_at  TIMESTAMPTZ DEFAULT NOW()
);

-- Index cho performance
CREATE INDEX idx_products_category ON products(category_id);
CREATE INDEX idx_orders_created_at ON orders(created_at DESC);
CREATE INDEX idx_orders_store_cashier ON orders(store_id, cashier_id);
```

---

### 3. Thiết kế API

**Chuẩn API Tech Lead thiết lập:**
```
Versioning: /api/v1/...
Auth: JWT Bearer token
Response format: chuẩn hóa success/error
Pagination: cursor-based hoặc offset-based
Filtering: ?category_id=xxx&status=active
Sorting: ?sort=created_at&order=desc
Error codes: định nghĩa rõ ràng
```

**Error Code Convention:**
```
AUTH_001: Token không hợp lệ
AUTH_002: Token hết hạn
PRODUCT_001: Sản phẩm không tồn tại
PRODUCT_002: Tên sản phẩm đã tồn tại
ORDER_001: Đơn hàng không tồn tại
ORDER_002: Không thể hủy đơn đã thanh toán
```

---

### 4. Thiết lập môi trường phát triển

**Tech Lead setup cho cả team:**
```
□ Repository structure (thư mục, cách đặt tên file)
□ Branching strategy (Git Flow, GitHub Flow)
□ Coding standards và linting rules
□ Code formatter (Prettier, ESLint...)
□ Docker Compose cho local development
□ CI/CD pipeline cơ bản
□ Environment variables management
□ Database migration tool (Flyway, Liquibase, Prisma Migrate...)
□ API documentation (Swagger setup)
□ Testing framework và coverage requirements
```

**Project structure ví dụ (Node.js):**
```
src/
├── config/          # Cấu hình (database, jwt, etc.)
├── controllers/     # Nhận request, trả response
├── services/        # Business logic
├── repositories/    # Tương tác database
├── middlewares/     # Auth, validation, logging
├── models/          # Database models/entities
├── routes/          # Định nghĩa route
├── utils/           # Helper functions
├── validations/     # Input validation schemas
└── tests/           # Unit và integration tests
```

---

### 5. Code Review

**Tech Lead review mọi Pull Request trước khi merge:**

**Checklist code review:**
```
Architecture:
□ Có theo đúng kiến trúc đã thiết kế không?
□ Logic ở đúng layer không (controller/service/repo)?

Business Logic:
□ Xử lý đúng business rule không?
□ Có handle edge case không?

Code Quality:
□ Đặt tên biến/hàm rõ nghĩa?
□ Hàm không quá dài (> 50 dòng → xem xét tách)?
□ Không có dead code?
□ Không có magic number/string?

Security:
□ Validate input đủ chưa?
□ Có lộ sensitive data không?
□ Có SQL injection risk không?

Performance:
□ Có N+1 query không?
□ Index đã dùng đúng chưa?
□ Có thể cache không?

Testing:
□ Test coverage đủ chưa?
□ Test case có cover edge case không?
```

---

### 6. Giải quyết vấn đề kỹ thuật phức tạp

**Những vấn đề Tech Lead thường phải xử lý:**
```
- Race condition khi nhiều người dùng tạo đơn cùng lúc
  → Dùng database transactions + row-level locking

- Performance chậm khi dữ liệu lớn
  → Analyze query, thêm index, pagination, caching

- Tích hợp API bên ngoài không ổn định
  → Retry logic, circuit breaker, timeout, fallback

- Memory leak trong long-running process
  → Profiling, giải phóng resource đúng cách

- Vấn đề đồng bộ dữ liệu giữa hệ thống
  → Idempotency, event sourcing, reconciliation
```

---

## Tài liệu Tech Lead phụ trách

| Tài liệu | Nội dung |
|----------|----------|
| Architecture Document | Kiến trúc tổng thể |
| ADR (Architecture Decision Records) | Lý do mỗi quyết định kỹ thuật |
| Database Schema | ERD và mô tả bảng |
| API Design Document | Tất cả endpoints |
| Coding Standards | Quy tắc code cho team |
| Infrastructure Architecture | Sơ đồ hạ tầng |
| Security Design | Các cơ chế bảo mật |

---

## Kỹ năng cần có

```
Technical:
  - Thành thạo ít nhất 1 backend language
  - Hiểu sâu về database (query optimization, transactions)
  - Hiểu về distributed systems
  - Security best practices
  - CI/CD, Docker, cloud cơ bản

Leadership:
  - Mentor junior developer
  - Code review hiệu quả
  - Giải thích kỹ thuật cho non-technical
  - Quyết định trade-off kỹ thuật
```
