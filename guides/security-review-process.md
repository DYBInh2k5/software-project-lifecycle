# Quy trình Security Review

Bảo mật không phải việc làm một lần trước khi go-live. File này định nghĩa **khi nào** và **làm gì** ở mỗi giai đoạn.

---

## Security tại từng giai đoạn

### Giai đoạn Design
```
Tech Lead làm:
  □ Threat Modeling: liệt kê tài sản cần bảo vệ, ai có thể tấn công, cách tấn công
  □ Xác định authentication method (JWT, OAuth2, session)
  □ Thiết kế RBAC (Role-Based Access Control)
  □ Xác định dữ liệu nhạy cảm cần mã hóa
  □ Xác định audit log cần ghi lại
```

### Giai đoạn Development
```
Dev làm mỗi PR:
  □ Không hardcode secret (dùng env variable)
  □ Parameterized queries (không string concat SQL)
  □ Validate và sanitize input đầu vào
  □ Không log dữ liệu nhạy cảm (password, token, PII)
  □ Dùng HTTPS cho mọi external call

Tech Lead làm trong code review:
  □ Check injection risks (SQL, NoSQL, Command)
  □ Check broken access control (user A xem được data user B không?)
  □ Check sensitive data exposure trong response
  □ Check error message không lộ stack trace
```

### Trước khi go-live – Security Checklist bắt buộc

**Infrastructure:**
```
□ HTTPS bật, HTTP redirect sang HTTPS
□ SSL certificate hợp lệ, auto-renew
□ Security headers đã cấu hình (HSTS, X-Frame-Options, CSP...)
□ Firewall chỉ mở port cần thiết (80, 443, 22 với IP whitelist)
□ SSH: key-based auth, disable root login, disable password auth
□ fail2ban cài đặt
□ OS và packages đã update bản vá mới nhất
```

**Application:**
```
□ Tất cả API endpoint đã có authentication (trừ public endpoints có lý do)
□ Authorization đúng (user chỉ xem được data của mình / role)
□ Rate limiting bật cho login endpoint (chống brute force)
□ Password được hash bằng bcrypt (cost factor ≥ 10)
□ Sensitive data (card number, CCCD) được mã hóa trong DB
□ File upload: validate type, size, lưu ngoài webroot
□ CORS cấu hình đúng (không wildcard *)
```

**Secrets & Config:**
```
□ Không có secret nào trong source code / Git history
□ .env file không được commit
□ Database password đủ mạnh (≥ 16 ký tự, random)
□ JWT secret key đủ dài (≥ 256 bit)
□ API key của bên thứ ba đã lưu vào secrets manager
```

**Data:**
```
□ Backup tự động và đã test restore
□ Database không public internet (chỉ app server kết nối được)
□ Audit log bật cho các hành động quan trọng
```

---

## OWASP Top 10 – Checklist nhanh cho QA

Với mỗi API endpoint và form, QA phải test:

```
A01 – Broken Access Control:
  □ Thay đổi ID trong URL/body để xem dữ liệu người khác
  □ Gọi API cần quyền admin bằng tài khoản thường
  □ Thử IDOR (Insecure Direct Object Reference)

A02 – Cryptographic Failures:
  □ Có dữ liệu nhạy cảm nào truyền qua HTTP không?
  □ Response có lộ dữ liệu không cần thiết không?

A03 – Injection:
  □ Nhập vào ô text: ' OR 1=1 --
  □ Nhập vào ô text: <script>alert(1)</script>
  □ Nhập vào ô text: ../../../etc/passwd

A04 – Insecure Design:
  □ Có thể reset password của người khác không?
  □ Có thể enumerate user IDs không?

A05 – Security Misconfiguration:
  □ Error page có lộ stack trace không?
  □ Default credentials đã đổi chưa?
  □ Debug mode đã tắt chưa?

A07 – Authentication Failures:
  □ Brute force: thử login sai 20 lần liên tiếp → có bị block không?
  □ Token hết hạn: gọi API với token cũ → 401?
  □ Logout: sau logout, token cũ có dùng được không?
```

---

## Incident Response – Khi bị tấn công

```
Phát hiện:
  → Từ monitoring alert
  → Từ khách hàng báo
  → Từ security scan

Ngay lập tức (T+0 – T+30 phút):
  1. PM + Tech Lead assess mức độ
  2. Nếu data breach → thông báo Ban GĐ ngay
  3. Isolate hệ thống bị ảnh hưởng nếu cần
  4. Thu thập log, preserve evidence

Ngắn hạn (T+1 – T+24 giờ):
  5. Fix lỗ hổng
  6. Rotate tất cả credentials liên quan
  7. Deploy fix
  8. Verify fix hoạt động

Thông báo:
  → Khách hàng: thông báo ngay nếu data của họ bị ảnh hưởng
  → KHÔNG tự ý giấu security incident
  → Nếu dữ liệu cá nhân (PII) bị lộ → có thể cần thông báo theo PDPA

Sau sự cố:
  → Viết Security Incident Report
  → Root cause analysis
  → Cải thiện để không tái diễn
```
