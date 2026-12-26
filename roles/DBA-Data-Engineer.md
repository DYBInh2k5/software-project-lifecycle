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
| Development | Review câu query của Dev, viết migration an toàn, xây dựng ETL pipeline |
| Testing | Test hiệu năng (Load Test) trên dữ liệu lớn, kiểm tra index |
| Deployment | Cấu hình Backup/Restore, High Availability (HA), phân quyền truy cập DB |
| Maintenance | Theo dõi slow query, tối ưu hiệu năng, xử lý sự cố đầy ổ cứng/deadlock |

---

## Công việc chi tiết

### 1. Thiết kế & Tối ưu Database (DBA)
- **Schema & Index:** Thiết kế bảng chuẩn hóa (Normalization) hoặc phi chuẩn hóa (Denormalization) hợp lý; đánh Index đúng chỗ để tăng tốc độ đọc mà không làm chậm tốc độ ghi.
- **Performance Tuning:** Phân tích `EXPLAIN ANALYZE` các câu SQL chậm (Slow Query), xử lý khóa bảng (Lock/Deadlock).
- **Backup & Disaster Recovery:** Lập lịch backup tự động (hàng ngày/hàng giờ) và **định kỳ diễn tập Restore** để chắc chắn file backup dùng được khi có sự cố.
- **High Availability & Scaling:** Cấu hình Master-Slave (Primary-Replica), Connection Pooling, Partitioning bảng lớn.

### 2. Xây dựng Data Pipeline (Data Engineer)
- **ETL / ELT:** Trích xuất dữ liệu (Extract) → Làm sạch/Biến đổi (Transform) → Đổ vào Data Warehouse (Load) như BigQuery, Snowflake, Redshift.
- **Data Quality:** Đảm bảo dữ liệu sạch, không bị trùng lặp, không bị thiếu (missing values) trước khi đưa lên Dashboard cho sếp xem.

---

## Deliverables (Đầu ra chính)
- ERD (Entity Relationship Diagram) & Database Schema chuẩn
- Kế hoạch Backup & Disaster Recovery (RPO/RTO)
- Data Pipeline (Airflow, dbt...) & Data Warehouse phục vụ phân tích

---

## Kỹ năng cần thiết
- **DBA:** Thành thạo SQL, kiến thức sâu về PostgreSQL/MySQL/Oracle, Linux, Monitoring (Prometheus, PMM).
- **Data Engineer:** Python, SQL nâng cao, Apache Airflow, Spark, Kafka, dbt, Cloud Data Warehouse (BigQuery/Snowflake).
