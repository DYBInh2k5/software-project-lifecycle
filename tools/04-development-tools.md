# Công cụ Phát triển (Development Tools)

Dùng bởi: **Backend Dev, Frontend Dev, Mobile Dev, Tech Lead**

---

## 1. VS Code – IDE phổ biến nhất

**Website:** https://code.visualstudio.com  
**Giá:** Miễn phí  
**Dùng khi:** JavaScript/TypeScript, Python, PHP, Go, và hầu hết ngôn ngữ

### Extensions VS Code thiết yếu cho dự án

**General (mọi người):**
```
GitLens           → Xem git blame, history trực tiếp trong editor
Git Graph         → Visualize git branches đẹp
Prettier          → Auto format code
ESLint            → Linting cho JS/TS
EditorConfig      → Nhất quán indent, encoding giữa các máy
TODO Highlight    → Highlight comment TODO/FIXME
Error Lens        → Hiển thị lỗi inline
Path Intellisense → Autocomplete đường dẫn file
DotENV            → Syntax highlight cho .env file
```

**Backend (Node.js):**
```
REST Client       → Gửi HTTP request ngay trong VS Code (thay Postman nhẹ)
Thunder Client    → REST client built-in VS Code
Docker            → Quản lý container từ VS Code
Database Client   → Xem và query database trực tiếp
```

**Frontend:**
```
Tailwind CSS IntelliSense  → Autocomplete Tailwind classes
ES7+ React Snippets         → Snippets cho React
Auto Rename Tag             → Rename HTML tag tự động
CSS Peek                    → Go to CSS definition
```

### Settings VS Code nên cấu hình team
```json
// .vscode/settings.json (commit vào repo)
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.tabSize": 2,
  "files.eol": "\n",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}

// .vscode/extensions.json (gợi ý extension cho team)
{
  "recommendations": [
    "eamodio.gitlens",
    "esbenp.prettier-vscode",
    "dbaeumer.vscode-eslint",
    "humao.rest-client"
  ]
}
```

---

## 2. IntelliJ IDEA / WebStorm / PyCharm – IDE JetBrains

**Website:** https://www.jetbrains.com  
**Giá:** Từ $6.90/tháng (All Products Pack), sinh viên miễn phí  
**Dùng khi:** Java/Kotlin (IntelliJ), JavaScript (WebStorm), Python (PyCharm)

### Khi nào chọn JetBrains thay VS Code
```
Chọn IntelliJ IDEA khi:
  - Dự án Java/Spring Boot (refactoring tools mạnh hơn)
  - Cần deep code analysis

Chọn WebStorm khi:
  - Dự án JavaScript/TypeScript lớn
  - Cần JavaScript-specific features

VS Code vẫn tốt hơn khi:
  - Miễn phí
  - Nhẹ hơn
  - Extension ecosystem rộng hơn
```

---

## 3. Git – Version Control

**Website:** https://git-scm.com  
**Giá:** Miễn phí  
**Dùng khi:** Luôn luôn – không dự án nào không dùng Git

### Git workflow chuẩn cho team

**Git Flow (dự án có release cycle rõ ràng):**
```
main          ← Production code (chỉ merge từ release/hotfix)
develop       ← Base branch để merge feature vào
feature/xxx   ← Từng tính năng mới
release/x.x   ← Chuẩn bị release
hotfix/xxx    ← Sửa lỗi khẩn cấp trên Production
```

**GitHub Flow (đơn giản hơn, Agile):**
```
main          ← Luôn deployable
feature/xxx   ← Từng tính năng, merge thẳng vào main qua PR
```

### Commit message convention (Conventional Commits)
```
Format: <type>(<scope>): <description>

Types:
  feat:     Tính năng mới
  fix:      Sửa lỗi
  docs:     Thay đổi tài liệu
  style:    Format code (không ảnh hưởng logic)
  refactor: Refactor code
  test:     Thêm/sửa test
  chore:    Cấu hình, build scripts

Ví dụ:
  feat(order): add create order API
  fix(payment): correct total calculation when applying voucher
  docs(api): update Swagger for product endpoints
  test(inventory): add unit tests for stock decrease
```

### .gitignore quan trọng
```
# .gitignore
node_modules/
.env
.env.local
.env.production
dist/
build/
*.log
.DS_Store
Thumbs.db
coverage/
.idea/
.vscode/settings.json  # Trừ file settings team dùng chung
```

---

## 4. GitHub / GitLab – Code hosting & CI/CD

### GitHub vs GitLab

| Tiêu chí | GitHub | GitLab |
|----------|--------|--------|
| Phổ biến | Hơn | Kém hơn |
| CI/CD | GitHub Actions | GitLab CI (mạnh hơn) |
| Self-hosted | ✗ (GitHub Enterprise) | ✓ (miễn phí) |
| Private repo miễn phí | ✓ | ✓ |
| Issue tracking | Cơ bản | Chi tiết hơn |
| Container registry | ✓ | ✓ |

### Pull Request / Merge Request best practices
```
Tạo PR:
  □ Title rõ ràng: "[POS-123] Add create order API"
  □ Description đủ: mô tả, cách test, screenshots
  □ Self-review trước khi assign reviewer
  □ Link Jira task
  □ Không có conflict
  □ CI/CD pass

Review PR:
  □ Review trong 24 giờ (không để block người khác)
  □ Comment cụ thể, không mơ hồ
  □ Phân loại comment: Blocking / Non-blocking / Question
  □ Approve khi satisfied, Request Changes khi có vấn đề

Branch protection rules (GitHub/GitLab settings):
  □ Require PR trước khi merge vào main/develop
  □ Require ít nhất 1 reviewer approve
  □ Require CI pass
  □ Không cho force push
```

---

## 5. Postman / Insomnia – API Testing

**Postman Website:** https://postman.com  
**Insomnia Website:** https://insomnia.rest  
**Giá:** Miễn phí (cơ bản), Postman từ $14/người/tháng (team features)

### Dùng Postman trong dự án

**Tổ chức Postman Collection:**
```
Collection: [Tên Dự Án] API
├── 🔐 Auth
│   ├── Login
│   ├── Refresh Token
│   └── Logout
├── 📦 Products
│   ├── GET /products (list)
│   ├── GET /products/:id
│   ├── POST /products
│   ├── PUT /products/:id
│   └── DELETE /products/:id
├── 🛒 Orders
│   ├── POST /orders (create)
│   ├── GET /orders/:id
│   └── PATCH /orders/:id/cancel
└── ...
```

**Environment variables trong Postman:**
```json
{
  "base_url": "https://test.posapp.com/api/v1",
  "access_token": "{{auto-set after login}}",
  "admin_email": "admin@test.com",
  "admin_password": "Test@123"
}
```

**Pre-request script tự động lấy token:**
```javascript
// Chạy trước mỗi request → tự động login nếu chưa có token
const token = pm.environment.get('access_token');
if (!token) {
  pm.sendRequest({
    url: pm.environment.get('base_url') + '/auth/login',
    method: 'POST',
    body: {
      mode: 'raw',
      raw: JSON.stringify({
        email: pm.environment.get('admin_email'),
        password: pm.environment.get('admin_password')
      })
    }
  }, (err, res) => {
    pm.environment.set('access_token', res.json().data.accessToken);
  });
}
```

**Automated API Tests:**
```javascript
// Tests tab trong Postman
pm.test("Status is 200", () => {
  pm.response.to.have.status(200);
});

pm.test("Response has data", () => {
  const json = pm.response.json();
  pm.expect(json.success).to.be.true;
  pm.expect(json.data).to.be.an('array');
});

pm.test("Response time < 500ms", () => {
  pm.expect(pm.response.responseTime).to.be.below(500);
});
```

---

## 6. Docker – Containerization

**Website:** https://docker.com  
**Giá:** Miễn phí (Docker Desktop cần license cho team > 250 người)  
**Dùng khi:** Đóng gói ứng dụng, nhất quán môi trường dev/staging/production

### Dockerfile ví dụ (Node.js)
```dockerfile
# Multi-stage build để giảm image size
FROM node:18-alpine AS builder
WORKDIR /app
COPY package*.json ./
RUN npm ci --only=production

FROM node:18-alpine AS runner
WORKDIR /app
# Non-root user (security)
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
COPY --from=builder /app/node_modules ./node_modules
COPY --chown=appuser:appgroup . .
USER appuser
EXPOSE 3000
CMD ["node", "src/index.js"]
```

### Docker Compose cho local dev
```yaml
# docker-compose.dev.yml
services:
  app:
    build: .
    ports: ["3000:3000"]
    volumes: ["./src:/app/src"]  # Hot reload
    environment:
      DATABASE_URL: postgresql://dev:dev@postgres:5432/posapp
      REDIS_URL: redis://redis:6379
    depends_on: [postgres, redis]

  postgres:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: posapp
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev
    ports: ["5432:5432"]
    volumes: ["postgres_data:/var/lib/postgresql/data"]

  redis:
    image: redis:7-alpine
    ports: ["6379:6379"]

volumes:
  postgres_data:
```

---

## 7. Công cụ hỗ trợ Code Quality

### ESLint + Prettier – Linting & Formatting
```json
// .eslintrc.json
{
  "extends": ["eslint:recommended", "plugin:@typescript-eslint/recommended"],
  "rules": {
    "no-console": "warn",
    "no-unused-vars": "error"
  }
}

// .prettierrc
{
  "semi": true,
  "singleQuote": true,
  "tabWidth": 2,
  "trailingComma": "es5"
}
```

### Husky + lint-staged – Chặn commit code xấu
```json
// package.json
{
  "husky": {
    "hooks": {
      "pre-commit": "lint-staged",
      "commit-msg": "commitlint --edit $1"
    }
  },
  "lint-staged": {
    "*.{ts,tsx,js}": ["eslint --fix", "prettier --write"],
    "*.{json,md}": ["prettier --write"]
  }
}
```

### SonarQube / SonarCloud – Static Code Analysis
```
Phát hiện:
  - Code smells (code xấu)
  - Bugs tiềm ẩn
  - Security vulnerabilities
  - Duplicated code
  - Test coverage thiếu

Tích hợp vào CI/CD pipeline:
  → Tự động scan mỗi khi push code
  → Block merge nếu quality gate fail
```

---

## 8. Công cụ Database

| Công cụ | Dùng cho | Giá |
|---------|---------|-----|
| DBeaver | Mọi database (PostgreSQL, MySQL, MongoDB...) | Miễn phí |
| TablePlus | macOS/Windows, giao diện đẹp | Từ $49 |
| DataGrip (JetBrains) | Chuyên sâu, nhiều tính năng | Từ $5.90/tháng |
| pgAdmin | Chỉ PostgreSQL | Miễn phí |
| Redis Insight | Redis | Miễn phí |
| MongoDB Compass | MongoDB | Miễn phí |

### dbdiagram.io – Vẽ ERD bằng code
```
Dùng syntax đơn giản để vẽ ERD:

Table orders {
  id uuid [pk]
  customer_id uuid [ref: > customers.id]
  total decimal
  status varchar
  created_at timestamp
}

Table order_items {
  id uuid [pk]
  order_id uuid [ref: > orders.id]
  product_id uuid [ref: > products.id]
  quantity int
  price decimal
}
```

---

## 9. Swagger UI / OpenAPI – API Documentation

```yaml
# Tự động generate docs từ code annotations
# Node.js với swagger-jsdoc

/**
 * @swagger
 * /api/v1/products:
 *   get:
 *     summary: Lấy danh sách sản phẩm
 *     tags: [Products]
 *     parameters:
 *       - in: query
 *         name: page
 *         schema:
 *           type: integer
 *           default: 1
 *       - in: query
 *         name: search
 *         schema:
 *           type: string
 *     responses:
 *       200:
 *         description: Danh sách sản phẩm
 */
```

Sau đó truy cập `http://localhost:3000/api/docs` để xem Swagger UI.
