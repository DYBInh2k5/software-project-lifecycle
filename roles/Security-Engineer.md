# Vai trò: Security Engineer (AppSec / SecOps)

## Tổng quan
**Security Engineer** là người bảo vệ hệ thống, dữ liệu khách hàng và uy tín công ty khỏi các cuộc tấn công mạng, rò rỉ dữ liệu. Trong dự án hiện đại (DevSecOps), bảo mật không phải là việc "làm sau cùng trước khi go-live" mà được tích hợp ngay từ khâu thiết kế đến khi viết code và vận hành.

---

## Security Engineer tham gia ở giai đoạn nào?

| Giai đoạn | Việc Security Engineer làm |
|-----------|----------------------------|
| System Design | **Threat Modeling** – phân tích các điểm yếu tiềm ẩn trong kiến trúc |
| Development | Security Code Review, tích hợp công cụ quét lỗ hổng tự động (SAST/SCA) vào CI/CD |
| Testing | **Penetration Testing (Pentest)**, quét lỗ hổng ứng dụng (DAST) |
| Deployment | Kiểm tra cấu hình Cloud, Firewall, SSL/TLS, quản lý Secret (Vault/KMS) |
| Maintenance | Giám sát cảnh báo xâm nhập, vá lỗ hổng (Patching), xử lý sự cố (Incident Response) |

---

## Công việc chi tiết

### 1. Application Security (AppSec)
- Kiểm tra và ngăn chặn các lỗ hổng phổ biến theo **OWASP Top 10**:
  - **Broken Access Control:** User A xem/sửa được dữ liệu của User B (IDOR).
  - **Injection (SQLi, XSS):** Chèn mã độc vào ô nhập liệu.
  - **Cryptographic Failures:** Lưu mật khẩu không băm (bcrypt/Argon2), truyền dữ liệu không mã hóa HTTPS.
- Quét thư viện bên thứ 3 (Dependencies) xem có lỗ hổng CVE nào đã biết không (Snyk, Dependabot).

### 2. Penetration Testing (Pentest)
- Đóng vai hacker (Ethical Hacker) để thử tấn công hệ thống trên môi trường Staging trước khi ra mắt khách hàng, sau đó viết báo cáo chi tiết cách tái hiện và hướng dẫn Dev cách vá.

### 3. Tuân thủ & Quản lý rủi ro (Compliance)
- Đảm bảo hệ thống tuân thủ các tiêu chuẩn bảo mật nếu dự án yêu cầu: **GDPR** (bảo vệ dữ liệu cá nhân châu Âu), **PCI-DSS** (thanh toán thẻ), **ISO 27001**, **HIPAA** (y tế).

---

## Deliverables (Đầu ra chính)
- Threat Model Document
- Penetration Test Report & Vulnerability Assessment
- Security Checklist & Incident Response Playbook
