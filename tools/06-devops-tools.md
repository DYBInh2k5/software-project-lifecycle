# Công cụ DevOps & Hạ tầng (DevOps Tools)

Dùng bởi: **DevOps Engineer, Tech Lead**

---

## 1. GitHub Actions / GitLab CI – CI/CD Pipeline

### GitHub Actions
**Website:** https://github.com/features/actions  
**Giá:** Miễn phí 2,000 phút/tháng (public repo miễn phí)

```yaml
# .github/workflows/ci.yml
name: CI Pipeline

on:
  push:
    branches: [develop, main]
  pull_request:
    branches: [develop, main]

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:15
        env:
          POSTGRES_DB: test_db
          POSTGRES_USER: test
          POSTGRES_PASSWORD: test
        options: >-
          --health-cmd pg_isready
          --health-interval 10s
          --health-timeout 5s
          --health-retries 5

    steps:
      - uses: actions/checkout@v4
      
      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '18'
          cache: 'npm'
      
      - name: Install dependencies
        run: npm ci
      
      - name: Run linting
        run: npm run lint
      
      - name: Run unit tests
        run: npm run test:unit -- --coverage
        env:
          DATABASE_URL: postgresql://test:test@localhost:5432/test_db
      
      - name: Upload coverage
        uses: codecov/codecov-action@v3
  
  build-and-deploy-staging:
    needs: test
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      
      - name: Build Docker image
        run: docker build -t ${{ secrets.REGISTRY }}/posapp:${{ github.sha }} .
      
      - name: Push to registry
        run: |
          echo ${{ secrets.REGISTRY_PASSWORD }} | docker login -u ${{ secrets.REGISTRY_USER }} --password-stdin
          docker push ${{ secrets.REGISTRY }}/posapp:${{ github.sha }}
      
      - name: Deploy to Staging
        run: |
          ssh deploy@${{ secrets.STAGING_HOST }} "
            docker pull ${{ secrets.REGISTRY }}/posapp:${{ github.sha }} &&
            docker-compose up -d --no-deps app
          "
```

### GitLab CI
```yaml
# .gitlab-ci.yml
stages:
  - test
  - build
  - deploy

variables:
  DOCKER_IMAGE: $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

test:
  stage: test
  image: node:18-alpine
  services:
    - postgres:15
  variables:
    POSTGRES_DB: test_db
    POSTGRES_USER: test
    POSTGRES_PASSWORD: test
    DATABASE_URL: postgresql://test:test@postgres/test_db
  script:
    - npm ci
    - npm run lint
    - npm test -- --coverage
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'
  artifacts:
    reports:
      coverage_report:
        coverage_format: cobertura
        path: coverage/cobertura-coverage.xml

build:
  stage: build
  only: [develop, main]
  script:
    - docker build -t $DOCKER_IMAGE .
    - docker push $DOCKER_IMAGE

deploy-staging:
  stage: deploy
  only: [develop]
  environment:
    name: staging
    url: https://staging.posapp.com
  script:
    - ssh deploy@$STAGING_HOST "docker pull $DOCKER_IMAGE && docker-compose up -d"

deploy-production:
  stage: deploy
  only: [main]
  when: manual  # Cần nhấn nút thủ công
  environment:
    name: production
    url: https://posapp.com
  script:
    - ssh deploy@$PROD_HOST "docker pull $DOCKER_IMAGE && docker-compose up -d"
```

---

## 2. Nginx – Web Server / Reverse Proxy

**Website:** https://nginx.org  
**Giá:** Miễn phí  
**Dùng khi:** Luôn luôn – làm reverse proxy cho backend, serve frontend

```nginx
# /etc/nginx/sites-available/posapp.com
server {
    listen 80;
    server_name posapp.com www.posapp.com;
    return 301 https://$server_name$request_uri;  # Redirect HTTP → HTTPS
}

server {
    listen 443 ssl http2;
    server_name posapp.com www.posapp.com;

    # SSL
    ssl_certificate /etc/letsencrypt/live/posapp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/posapp.com/privkey.pem;
    ssl_protocols TLSv1.2 TLSv1.3;

    # Security headers
    add_header X-Frame-Options "DENY" always;
    add_header X-Content-Type-Options "nosniff" always;
    add_header X-XSS-Protection "1; mode=block" always;
    add_header Strict-Transport-Security "max-age=31536000" always;

    # Frontend (React build)
    location / {
        root /var/www/posapp/dist;
        try_files $uri $uri/ /index.html;  # SPA routing
        
        # Cache static assets
        location ~* \.(js|css|png|jpg|ico|svg)$ {
            expires 1y;
            add_header Cache-Control "public, immutable";
        }
    }

    # Backend API
    location /api/ {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        
        # Timeouts
        proxy_connect_timeout 60s;
        proxy_send_timeout 60s;
        proxy_read_timeout 60s;
        
        # Rate limiting
        limit_req zone=api burst=20 nodelay;
    }

    # Gzip
    gzip on;
    gzip_types text/plain application/json application/javascript text/css;
    gzip_min_length 1000;
}
```

---

## 3. Certbot / Let's Encrypt – SSL miễn phí

**Website:** https://certbot.eff.org  
**Giá:** Hoàn toàn miễn phí  

```bash
# Cài đặt và lấy certificate
sudo apt install certbot python3-certbot-nginx
sudo certbot --nginx -d posapp.com -d www.posapp.com

# Auto-renew (cron job)
# Certificate hết hạn sau 90 ngày, certbot tự renew
sudo systemctl enable certbot.timer
sudo systemctl start certbot.timer
```

---

## 4. Monitoring Stack

### Prometheus + Grafana – Metrics & Visualization

**Prometheus:** Thu thập metrics từ hệ thống  
**Grafana:** Visualize metrics thành dashboard đẹp

```yaml
# docker-compose.monitoring.yml
services:
  prometheus:
    image: prom/prometheus
    volumes:
      - ./prometheus.yml:/etc/prometheus/prometheus.yml
    ports: ["9090:9090"]

  grafana:
    image: grafana/grafana
    ports: ["3001:3000"]
    environment:
      GF_SECURITY_ADMIN_PASSWORD: admin123
    volumes:
      - grafana_data:/var/lib/grafana

  node-exporter:  # Metrics hệ thống (CPU, RAM, Disk)
    image: prom/node-exporter
    ports: ["9100:9100"]
```

**Metrics quan trọng cần theo dõi:**
```
System:
  node_cpu_seconds_total      → CPU usage
  node_memory_MemAvailable_bytes → Memory còn trống
  node_disk_io_time_seconds   → Disk I/O
  node_filesystem_free_bytes  → Disk space

Application:
  http_requests_total         → Tổng requests
  http_request_duration_seconds → Response time
  http_requests_errors_total  → Lỗi

Database:
  pg_stat_activity            → Active connections
  pg_database_size_bytes      → DB size
```

---

### Sentry – Error Tracking

**Website:** https://sentry.io  
**Giá:** Miễn phí 5,000 errors/tháng, từ $26/tháng  

```javascript
// Backend (Node.js)
import * as Sentry from "@sentry/node";

Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,
  integrations: [
    new Sentry.Integrations.Http({ tracing: true }),
    new Sentry.Integrations.Express({ app }),
    new Sentry.Integrations.Postgres(),
  ],
});

// Mỗi lỗi unhandled tự động được:
// 1. Gửi lên Sentry
// 2. Notify qua Slack/email
// 3. Có full stack trace, user context, breadcrumbs
```

**Thông tin Sentry cung cấp khi có lỗi:**
```
- Stack trace đầy đủ
- Request info (URL, method, headers, body)
- User info (nếu đăng nhập)
- Environment variables
- Breadcrumbs: 10 hành động trước khi lỗi
- Số lần lỗi xảy ra
- Lỗi xảy ra ở phiên bản nào
- Browser/OS của user
```

---

### UptimeRobot – Uptime Monitoring miễn phí

**Website:** https://uptimerobot.com  
**Giá:** Miễn phí 50 monitors (kiểm tra mỗi 5 phút)

```
Setup:
  - Thêm URL cần monitor (API health check endpoint)
  - Cấu hình alert: email, Slack, Telegram
  - Set interval: mỗi 1-5 phút
  
Alert khi:
  - Site down
  - Response time > threshold
  - SSL hết hạn trong 7 ngày
  
Tạo status page:
  - Public page: https://status.posapp.com
  - Khách hàng tự check uptime
```

---

## 5. HashiCorp Vault / AWS Secrets Manager – Quản lý Secrets

**Vault:** https://www.vaultproject.io (self-hosted, miễn phí)  
**AWS Secrets Manager:** Từ $0.40/secret/tháng

### Tại sao cần Secrets Manager
```
Không được làm:
  ✗ Hardcode API key trong code
  ✗ Lưu .env file lên Git
  ✗ Share password qua Slack/email
  ✗ Dùng 1 password cho tất cả môi trường

Phải làm:
  ✓ Lưu secrets trong Vault/Secrets Manager
  ✓ App đọc secrets khi khởi động
  ✓ Rotate secrets định kỳ
  ✓ Audit log ai đọc secret nào
```

---

## 6. Terraform – Infrastructure as Code

**Website:** https://terraform.io  
**Giá:** Miễn phí (open source)  
**Dùng khi:** Muốn quản lý hạ tầng như code (IaC)

```hcl
# main.tf – Tạo server AWS bằng code
provider "aws" {
  region = "ap-southeast-1"
}

resource "aws_instance" "posapp" {
  ami           = "ami-0c02fb55956c7d316"  # Ubuntu 22.04
  instance_type = "t3.medium"
  
  tags = {
    Name        = "posapp-production"
    Environment = "production"
    Project     = "POSAPP"
  }
  
  root_block_device {
    volume_size = 50
    volume_type = "gp3"
  }
}

resource "aws_db_instance" "posapp_db" {
  engine         = "postgres"
  engine_version = "15.3"
  instance_class = "db.t3.medium"
  allocated_storage = 20
  
  db_name  = "posapp_prod"
  username = "posapp_user"
  password = var.db_password  # Từ biến, không hardcode
  
  backup_retention_period = 7
  deletion_protection     = true
}
```

**Lợi ích:**
```
✓ Hạ tầng được version control (Git)
✓ Dễ tạo lại môi trường giống nhau (dev, staging, prod)
✓ Peer review hạ tầng như review code
✓ Disaster recovery nhanh
```

---

## Checklist DevOps trước Go-live

```
Infrastructure:
  □ Server production đã cấu hình
  □ Firewall chỉ mở port cần thiết (80, 443, 22)
  □ SSH key-based auth, disable password login
  □ fail2ban cài đặt
  □ Automatic security updates bật

SSL/Domain:
  □ SSL certificate hợp lệ
  □ Auto-renew cấu hình
  □ HTTP → HTTPS redirect

Database:
  □ Backup tự động hàng ngày
  □ Test restore backup
  □ Connection string không public

CI/CD:
  □ Pipeline test tự động pass
  □ Deploy staging tự động khi merge develop
  □ Deploy production cần approval thủ công
  □ Rollback procedure đã test

Monitoring:
  □ Uptime monitoring bật
  □ Error tracking (Sentry) hoạt động
  □ Alert đến đúng người
  □ Grafana dashboard setup

Security:
  □ Secrets không có trong code/Git
  □ Dependency vulnerabilities scan
  □ HTTPS everywhere
  □ Security headers đúng
```
