# Release Notes / Changelog Template

Release Notes thông báo cho khách hàng và team biết **phiên bản mới có gì**. Changelog là lịch sử kỹ thuật cho dev.

---

## Release Notes (gửi khách hàng)

---

### Phiên bản [X.Y.Z] – [DD/MM/YYYY]

> [1–2 câu tóm tắt phiên bản này tập trung vào gì]

**✨ Tính năng mới**
- [Mô tả tính năng bằng ngôn ngữ người dùng, không phải kỹ thuật]
  - [Chi tiết nếu cần]
- [Tính năng 2]

**🔧 Cải tiến**
- [Cải tiến 1: VD: Tốc độ tải danh sách đơn hàng nhanh hơn 2x]
- [Cải tiến 2]

**🐛 Lỗi đã sửa**
- [Lỗi 1: VD: Sửa lỗi tổng tiền không cập nhật khi xóa sản phẩm]
- [Lỗi 2]

**⚠️ Thay đổi cần chú ý**
- [Thay đổi nào ảnh hưởng đến cách người dùng làm việc]
- [Ví dụ: Quy trình xuất hóa đơn đã thay đổi, xem hướng dẫn tại...]

---

## Changelog (nội bộ / kỹ thuật)

Dùng format [Conventional Commits](https://www.conventionalcommits.org/):

---

### [X.Y.Z] – YYYY-MM-DD

#### Added
- `feat(order): add bulk cancel orders API`
- `feat(report): add export to Excel for revenue report`

#### Changed
- `feat(product): change SKU max length from 50 to 100 chars`
- `refactor(payment): extract payment calculation to service layer`

#### Fixed
- `fix(order): total not updated when removing item from cart` ([BUG-045])
- `fix(inventory): stock not restored on order cancellation` ([BUG-052])

#### Security
- `fix(auth): add rate limiting to login endpoint`
- `chore(deps): upgrade jsonwebtoken to 9.0.0 (CVE-2022-23529)`

#### Deprecated
- `GET /api/v1/orders/list` deprecated, use `GET /api/v1/orders` instead

---

### [X.Y-1.Z] – YYYY-MM-DD

[Phiên bản trước]

---

## Quy tắc đánh số phiên bản (Semantic Versioning)

```
MAJOR.MINOR.PATCH

MAJOR (X): Thay đổi không tương thích ngược (breaking change)
  Ví dụ: 1.0.0 → 2.0.0
  Khi nào: Xóa API cũ, đổi database schema không tương thích

MINOR (Y): Thêm tính năng mới, tương thích ngược
  Ví dụ: 1.0.0 → 1.1.0
  Khi nào: Thêm module mới, thêm API endpoint

PATCH (Z): Sửa lỗi, không thêm tính năng
  Ví dụ: 1.0.0 → 1.0.1
  Khi nào: Bug fix, security patch nhỏ

Pre-release:
  1.0.0-alpha.1  → Đang phát triển
  1.0.0-beta.2   → Đang test
  1.0.0-rc.1     → Release candidate
```

## Quy trình tạo Release Notes

```
Dev Lead / PM làm trước mỗi lần deploy:

1. Lấy danh sách commit/PR từ sprint vừa rồi:
   git log v1.0.0..HEAD --oneline

2. Nhóm theo loại: Added / Changed / Fixed / Security

3. Viết Release Notes cho khách hàng:
   - Dùng ngôn ngữ người dùng (không dùng technical jargon)
   - Chỉ nêu những gì người dùng thấy được
   - Highlight những thay đổi quan trọng

4. Gửi kèm theo notification deploy:
   - Slack #project-releases
   - Email cho khách hàng (nếu release lớn)
   - Cập nhật vào CHANGELOG.md trong repo
```
