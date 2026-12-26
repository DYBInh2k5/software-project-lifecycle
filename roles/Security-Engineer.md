# Vai trò: Security Engineer (AppSec / SecOps)

## Tổng quan
**Security Engineer** là người bảo vệ hệ thống, dữ liệu khách hàng và uy tín công ty khỏi các cuộc tấn công mạng, rò rỉ dữ liệu. Trong dự án hiện đại (**DevSecOps**), bảo mật không phải là việc "làm sau cùng trước khi go-live" mà được tích hợp ngay từ khâu thiết kế đến khi viết code và vận hành.

---

## Security Engineer tham gia ở giai đoạn nào?

| Giai đoạn | Việc Security Engineer làm |
|-----------|----------------------------|
| System Design | **Threat Modeling** – phân tích các điểm yếu tiềm ẩn trong kiến trúc trước khi code |
| Development | Security Code Review, tích hợp công cụ quét lỗ hổng tự động (SAST/SCA) vào CI/CD |
| Testing | **Penetration Testing (Pentest)**, quét lỗ hổng ứng dụng đang chạy (DAST) |
| Deployment | Kiểm tra cấu hình Cloud, Firewall, SSL/TLS, quản lý Secret (Vault/KMS) |
| Maintenance | Giám sát cảnh báo xâm nhập, vá lỗ hổng (Patching), xử lý sự cố (Incident Response) |

---

## Công việc chi tiết

### 1. Application Security (AppSec) – Ngăn chặn OWASP Top 10
- **Broken Access Control (Lỗi phân quyền):** Kiểm tra xem User A có thể đổi `id=100` thành `id=101` trên URL/API để xem trộm hóa đơn của User B không (IDOR).
- **Injection (SQLi, XSS):** Đảm bảo Backend dùng Parameterized Query/ORM và Frontend escape dữ liệu trước khi render.
- **Cryptographic Failures:** Mật khẩu bắt buộc phải băm bằng thuật toán an toàn (`bcrypt`, `Argon2`), không dùng MD5/SHA1; toàn bộ traffic dùng HTTPS/TLS 1.2+.
- **Security Misconfiguration:** Tắt chế độ Debug trên Production, không để lộ file `.env`, không dùng mật khẩu mặc định.
- **Quét thư viện bên thứ 3 (SCA):** Dùng Snyk, Trivy hoặc GitHub Dependabot để phát hiện các thư viện npm/pip/maven có lỗ hổng CVE nghiêm trọng.

### 2. Penetration Testing (Pentest)
- Đóng vai hacker (Ethical Hacker) tấn công thử vào môi trường Staging trước khi Go-live:
  - Thử brute-force đăng nhập, bypass OTP, leo thang đặc quyền (Privilege Escalation).
  - Viết báo cáo mức độ nghiêm trọng (**Critical / High / Medium / Low**), kèm các bước tái hiện chi tiết để Dev vá lỗi.

### 3. Bảo mật Hạ tầng & Quản lý Secret (SecOps)
- Tuyệt đối không commit API Key, DB Password lên Git. Dùng **AWS Secrets Manager, HashiCorp Vault** hoặc GitHub Secrets.
- Áp dụng nguyên tắc **Least Privilege (Quyền tối thiểu)**: Service nào chỉ được truy cập đúng tài nguyên nó cần.

### 4. Tuân thủ & Pháp lý (Compliance)
- Đảm bảo hệ thống đạt chuẩn nếu dự án yêu cầu: **GDPR** (bảo vệ dữ liệu cá nhân), **PCI-DSS** (thanh toán thẻ), **ISO 27001**, **HIPAA** (y tế), hoặc Nghị định bảo vệ dữ liệu cá nhân (PDPD) tại Việt Nam.

---

## Cách phối hợp với các role khác
- **Với Dev:** Không chỉ báo lỗi mà phải giải thích rõ *tại sao nguy hiểm* và *cách sửa an toàn*.
- **Với QA:** Phối hợp đưa các test case bảo mật cơ bản (test phân quyền, test input độc hại) vào quy trình test thường xuyên.
- **Với DevOps:** Cài đặt các bước quét bảo mật tự động (SAST/Container Scan) trong CI/CD pipeline.

---

## Deliverables (Đầu ra chính)
- Threat Model Document
- Penetration Test Report & Vulnerability Assessment
- Security Checklist & Incident Response Playbook (Kịch bản ứng cứu khi bị lộ dữ liệu/tấn công)

---

## Sai lầm thường gặp
1. **Bảo mật làm ở phút 89:** Gần ngày Go-live mới mang đi Pentest, phát hiện lỗi kiến trúc nghiêm trọng khiến dự án trễ hàng tháng.
2. **Quản lý Secret lỏng lẻo:** Gửi password database qua Slack/Zalo hoặc push nhầm file `.env` lên GitHub.
3. **Bỏ qua kiểm tra phân quyền ở Backend:** Chỉ ẩn nút bấm trên giao diện Frontend nhưng API Backend vẫn cho phép gọi trực tiếp.
