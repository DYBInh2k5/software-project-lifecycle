# Vai trò: Full-stack Developer

## Tổng quan
**Full-stack Developer** là lập trình viên có khả năng làm việc ở cả **Frontend** (giao diện người dùng) lẫn **Backend** (xử lý logic, API, Database), và đôi khi kiêm luôn một phần **DevOps** cơ bản. Đây là role cực kỳ phổ biến ở **Startup, team nhỏ (3–7 người)** hoặc các dự án cần tốc độ ra sản phẩm nhanh (MVP).

---

## Full-stack Dev tham gia ở giai đoạn nào?

| Giai đoạn | Việc Full-stack Dev làm |
|-----------|------------------------|
| System Design | Tham gia thiết kế Database, API Contract và cấu trúc Frontend |
| Development | **Chủ lực** – code cả giao diện lẫn API/Database cho trọn vẹn 1 tính năng (End-to-End) |
| Testing | Viết Unit Test, Integration Test; tự test luồng từ UI xuống DB |
| Deployment | Hỗ trợ cấu hình Docker, CI/CD cơ bản để đưa sản phẩm lên staging/production |
| Maintenance | Debug toàn diện (từ lỗi giao diện, mạng, API đến lỗi query Database) |

---

## Công việc chi tiết của Full-stack Dev

### 1. Phát triển End-to-End (E2E Feature Ownership)
- Thay vì chờ Frontend và Backend ghép nối, 1 Full-stack Dev có thể tự nhận trọn vẹn 1 tính năng (ví dụ: *Tính năng Thanh toán*):
  1. Thiết kế bảng trong Database & viết Migration.
  2. Viết API Backend xử lý logic và kết nối cổng thanh toán.
  3. Dựng giao diện Frontend từ Figma, gọi API và xử lý trạng thái loading/error.

### 2. Kết nối & Tối ưu toàn hệ thống
- Hiểu rõ luồng dữ liệu đi từ trình duyệt → HTTP Request → API → Database → Response → Render UI.
- Dễ dàng phát hiện nút thắt cổ chai (bottleneck): lỗi do render chậm ở Frontend hay do query chậm ở Backend.

### 3. Triển khai & Vận hành cơ bản
- Biết sử dụng Git, Docker, cấu hình biến môi trường (`.env`), đọc log trên server khi có sự cố.

---

## Bộ kỹ năng phổ biến
- **Frontend:** HTML/CSS, JavaScript/TypeScript, React / Next.js / Vue / Angular.
- **Backend:** Node.js (NestJS/Express), Python (FastAPI/Django), Java (Spring Boot), Go, hoặc C# (.NET).
- **Database:** PostgreSQL / MySQL (SQL) và MongoDB / Redis (NoSQL).
- **DevOps cơ bản:** Git, Docker, Nginx, CI/CD (GitHub Actions).

---

## Ưu điểm & Thách thức khi làm Full-stack
- **Ưu điểm:** Tự chủ cao, hiểu bức tranh tổng thể, rất có giá trị ở Startup hoặc làm Freelance/Indie Hacker.
- **Thách thức:** Kiến thức rộng nhưng dễ bị "nông" nếu không chịu đào sâu. Dễ bị quá tải (burnout) nếu ôm đồm cả thiết kế UI lẫn quản trị server phức tạp.
