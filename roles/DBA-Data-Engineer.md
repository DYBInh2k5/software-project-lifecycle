# Vai trò: Database Administrator (DBA) & Data Engineer

## Tổng quan
Trong dự án hiện đại, dữ liệu là tài sản lớn nhất. Nhóm này gồm 2 vai trò chính:
- **DBA (Database Administrator):** Người giữ cho hệ thống Database (PostgreSQL, MySQL, Oracle, SQL Server...) **chạy nhanh, an toàn, không mất dữ liệu và không bị sập** khi lượng người dùng tăng cao.
- **Data Engineer:** Người xây dựng **đường ống dữ liệu (Data Pipeline / ETL)** để gom dữ liệu từ nhiều nguồn (App, Web, CRM, Logs) về **Data Warehouse / Data Lake** phục vụ báo cáo BI và AI/ML.

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc DBA / Data Engineer làm |
|-----------|------------------------------|
| System Design | **Chủ lực** – thiết kế Database Schema, chọn loại DB (SQL vs NoSQL), chiến lược Sharding/Replication |
| Development | Review câu query & migration script của Dev, xây dựng ETL pipeline |
| Testing | Test hiệu năng (Load Test) trên dữ liệu lớn giả lập, kiểm tra index |
| Deployment | Cấu hình Backup/Restore, High Availability (HA), phân quyền truy cập DB (Least Privilege) |
| Maintenance | Theo dõi slow query, tối ưu hiệu năng, xử lý sự cố đầy ổ cứng/deadlock |

---

## Công việc chi tiết

### 1. Thiết kế & Tối ưu Database (DBA)
- **Schema & Index:**
  - Chọn kiểu dữ liệu tối ưu (ví dụ: dùng `BIGINT` / `UUID` phù hợp, dùng `DECIMAL` cho tiền tệ tuyệt đối không dùng `FLOAT`).
  - Đánh Index đúng cột hay dùng trong `WHERE`, `JOIN`, `ORDER BY`; tránh đánh Index bừa bãi làm chậm thao tác `INSERT/UPDATE`.
- **Performance Tuning:**
  - Đọc hiểu `EXPLAIN ANALYZE` để tìm nguyên nhân câu query chậm (Full Table Scan, N+1 Query).
  - Phát hiện và xử lý khóa bảng (Lock / Deadlock) khi nhiều người dùng thao tác đồng thời.
- **Backup & Disaster Recovery:**
  - Áp dụng nguyên tắc **3-2-1 Backup** (3 bản sao, 2 loại lưu trữ khác nhau, 1 bản ở nơi khác/Cloud khác).
  - Định nghĩa rõ **RPO** (chấp nhận mất tối đa bao nhiêu phút dữ liệu?) và **RTO** (phải khôi phục xong trong bao lâu?).
  - **Định kỳ diễn tập Restore** trên môi trường test — backup mà chưa từng restore thử coi như chưa có backup!
- **High Availability & Scaling:**
  - Cấu hình **Primary–Replica** (ghi vào Primary, đọc từ Replica để giảm tải).
  - Dùng Connection Pooling (PgBouncer), Partitioning cho các bảng log/giao dịch hàng trăm triệu dòng.

### 2. Xây dựng Data Pipeline (Data Engineer)
- **ETL / ELT:**
  - **Extract:** Lấy dữ liệu từ Production DB (qua CDC - Change Data Capture để không làm chậm app), API bên thứ 3, file CSV/Logs.
  - **Transform:** Làm sạch dữ liệu (xử lý null, trùng lặp, chuẩn hóa múi giờ/tiền tệ) bằng **dbt** hoặc **Spark**.
  - **Load:** Đưa vào **Data Warehouse** (BigQuery, Snowflake, Redshift, ClickHouse) để team Business/Marketing kéo báo cáo mà **không ảnh hưởng đến Database đang chạy App**.

---

## Cách phối hợp với các role khác
- **Với Backend Dev:** Review migration script trước khi chạy lên Production (ví dụ: tránh lệnh `ALTER TABLE` gây khóa bảng hàng giờ lúc cao điểm).
- **Với PO / Business / Data Analyst:** Cung cấp dữ liệu sạch, chính xác để làm Dashboard doanh thu, hành vi người dùng.
- **Với DevOps:** Phối hợp cấu hình hạ tầng lưu trữ, giám sát CPU/RAM/Disk IOPS của Database Server.

---

## Deliverables (Đầu ra chính)
- ERD (Entity Relationship Diagram) & Database Schema chuẩn
- Chính sách Backup & Disaster Recovery Plan (RPO/RTO)
- Data Pipeline (Airflow, dbt...) & Data Warehouse phục vụ phân tích

---

## Sai lầm thường gặp
1. **Không test Restore:** Hệ thống vẫn báo backup thành công mỗi đêm nhưng đến lúc sự cố mở ra thì file backup bị lỗi/rỗng.
2. **Cho Dev chạy query nặng trực tiếp trên Production DB:** Làm treo toàn bộ hệ thống của khách hàng.
3. **Lưu tiền bằng `FLOAT`/`DOUBLE`:** Gây sai số làm tròn khi tính toán tài chính.
