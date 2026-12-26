# Vai trò: Full-stack Developer

## Tổng quan
**Full-stack Developer** là lập trình viên có khả năng làm việc ở cả **Frontend** (giao diện người dùng) lẫn **Backend** (xử lý logic, API, Database), và đôi khi kiêm luôn một phần **DevOps** cơ bản. Đây là role cực kỳ phổ biến ở **Startup, team nhỏ (3–7 người)** hoặc các dự án cần tốc độ ra sản phẩm nhanh (MVP).

---

## Full-stack Dev tham gia ở giai đoạn nào?

| Giai đoạn | Việc Full-stack Dev làm |
|-----------|------------------------|
| Business Analysis | Góp ý tính khả thi kỹ thuật, đề xuất giải pháp đơn giản hơn cho nghiệp vụ phức tạp |
| System Design | Tham gia thiết kế Database Schema, API Contract và cấu trúc Frontend |
| Development | **Chủ lực** – code cả giao diện lẫn API/Database cho trọn vẹn 1 tính năng (End-to-End) |
| Testing | Viết Unit Test, Integration Test; tự test luồng từ UI xuống DB |
| Deployment | Hỗ trợ cấu hình Docker, CI/CD cơ bản để đưa sản phẩm lên staging/production |
| Maintenance | Debug toàn diện (từ lỗi giao diện, mạng, API đến lỗi query Database) |

---

## Công việc chi tiết của Full-stack Dev

### 1. Phát triển End-to-End (E2E Feature Ownership)
Thay vì phải chờ Backend viết xong API rồi Frontend mới làm giao diện, 1 Full-stack Dev có thể tự nhận trọn vẹn 1 tính năng (ví dụ: *Tính năng Đặt hàng*):
1. **Database:** Thiết kế bảng `orders`, `order_items`, viết script Migration & đánh Index.
2. **Backend:** Viết API `POST /api/orders`, validate dữ liệu, trừ tồn kho (dùng Database Transaction để tránh bán âm), tích hợp cổng thanh toán.
3. **Frontend:** Dựng màn hình giỏ hàng từ Figma, gọi API, xử lý trạng thái Loading / Success / Error thân thiện với người dùng.
4. **Testing:** Tự kiểm tra toàn bộ luồng trước khi bàn giao cho QA.

### 2. Kết nối & Tối ưu toàn hệ thống
- Hiểu rõ hành trình 1 request: `Trình duyệt → DNS/CDN → Nginx → Backend API → Cache (Redis) → Database → Response → Render UI`.
- Nhanh chóng khoanh vùng được lỗi nằm ở đâu (Frontend gửi sai payload, CORS, Backend bug hay Database chậm) mà không cần đổ lỗi qua lại giữa 2 team.

### 3. Triển khai & Vận hành cơ bản
- Biết viết `Dockerfile`, `docker-compose.yml` để chạy đồng bộ môi trường Dev/Staging.
- Quản lý biến môi trường (`.env`), cấu hình GitHub Actions để tự động chạy test và deploy khi merge code.

---

## Bộ kỹ năng phổ biến
- **Frontend:** HTML/CSS, JavaScript/TypeScript, React / Next.js / Vue / Angular, Tailwind CSS.
- **Backend:** Node.js (NestJS/Express), Python (FastAPI/Django), Java (Spring Boot), Go, hoặc C# (.NET).
- **Database:** PostgreSQL / MySQL (SQL) và MongoDB / Redis (NoSQL).
- **DevOps cơ bản:** Git, Linux CLI, Docker, Nginx, CI/CD (GitHub Actions).

---

## Khi nào nên dùng Full-stack vs Chuyên biệt (FE/BE riêng)?
- **Nên dùng Full-stack:** Team nhỏ, làm MVP/Startup, hệ thống CRUD/Admin Dashboard, cần giao tiếp ít nhưng ra sản phẩm nhanh.
- **Nên tách FE & BE riêng:** Hệ thống lớn, tải cao (High Traffic), giao diện phức tạp (Animation, Canvas, Design System lớn) hoặc Backend xử lý phân tán (Microservices, tài chính, thanh toán).

---

## Sai lầm thường gặp
1. **Biết nhiều nhưng cái gì cũng hời hợt:** Biết dựng giao diện nhưng CSS vỡ trên mobile; biết viết API nhưng quên bảo mật SQL Injection hoặc thiếu Transaction.
2. **Code trộn lẫn (Tightly Coupled):** Đưa logic nghiệp vụ xuống Frontend hoặc trả dữ liệu thô từ Database thẳng ra UI khiến sau này rất khó bảo trì.
3. **Ôm đồm quá tải:** Cố tự làm cả UI/UX Design, DevOps phức tạp dẫn đến burnout và giảm chất lượng code.
