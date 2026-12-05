# Vai trò: DevOps Engineer

## Tổng quan
DevOps xây dựng và vận hành **hạ tầng** cho phần mềm: server, CI/CD, monitoring, backup, security. Mục tiêu là phần mềm được deploy nhanh, chạy ổn định, phục hồi nhanh khi có sự cố.

---

## Tham gia ở giai đoạn nào?

| Giai đoạn | Việc làm |
|-----------|----------|
| Planning | Lên kế hoạch hạ tầng, estimate chi phí server |
| System Design | Thiết kế deployment architecture |
| Development | Setup CI/CD, môi trường dev/test |
| Testing | Duy trì môi trường test |
| Deployment | **Chủ lực** – triển khai production |
| Maintenance | Monitor, backup, security update |

---

## Công việc chi tiết

### 1. Setup môi trường Development

```bash
# Docker Compose cho local development
# docker-compose.yml
version: '3.8'
services:
  postgres:
    image: postgres:15
    environment:
      POSTGRES_DB: posapp_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: devpass
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7
    ports:
      - "6379:6379"

  minio:
    image: minio/minio
    command: server /data --console-address ":9001"
    ports:
      - "9000:9000"
      - "9001:9001"

volumes:
  postgres_data:
```

**Dev chỉ cần chạy:**
```bash
docker-compose up -d
```

---

### 2. Cài đặt CI/CD Pipeline

**GitLab CI ví dụ (.gitlab-ci.yml):**

```yaml
stages:
  - test
  - build
  - deploy-staging
  - deploy-production

variables:
  NODE_VERSION: "18"

# Chạy test tự động mỗi khi push code
run-tests:
  stage: test
  image: node:18
  script:
    - npm ci
    - npm run lint
    - npm run test:unit
    - npm run test:integration
  coverage: '/Lines\s*:\s*(\d+\.\d+)%/'

# Build Docker image
build-image:
  stage: build
  only:
    - develop
    - main
  script:
    - docker build -t $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA .
    - docker push $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA

# Deploy tự động lên Staging khi merge vào develop
deploy-staging:
  stage: deploy-staging
  only:
    - develop
  script:
    - ssh deploy@staging-server "
        docker pull $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA &&
        docker-compose -f /app/docker-compose.staging.yml up -d
      "

# Deploy Production – cần manual approval
deploy-production:
  stage: deploy-production
  only:
    - main
  when: manual  # Phải nhấn nút thủ công
  script:
    - ssh deploy@prod-server "
        docker pull $CI_REGISTRY_IMAGE:$CI_COMMIT_SHORT_SHA &&
        docker-compose -f /app/docker-compose.prod.yml up -d
      "
```

---

### 3. Cấu hình Server Production

**Checklist server production:**

```bash
# 1. Bảo mật cơ bản
□ Tắt root login SSH
□ Dùng SSH key thay password
□ Cấu hình UFW firewall (chỉ mở port cần thiết)
□ Cài fail2ban (chặn brute force)
□ Cập nhật OS thường xuyên

# 2. Web Server (Nginx)
□ Cấu hình HTTPS (SSL/TLS)
□ HTTP → HTTPS redirect
□ Gzip compression
□ Cache static files
□ Rate limiting
□ Hide server version

# Ví dụ Nginx config
server {
    listen 443 ssl http2;
    server_name api.posapp.com;
    
    ssl_certificate /etc/letsencrypt/live/api.posapp.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.posapp.com/privkey.pem;
    
    # Security headers
    add_header X-Frame-Options DENY;
    add_header X-Content-Type-Options nosniff;
    add_header Strict-Transport-Security "max-age=31536000";
    
    location / {
        proxy_pass http://localhost:3000;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}

# 3. Environment Variables
□ Lưu trong .env file, KHÔNG commit vào Git
□ Dùng secrets manager cho production (AWS Secrets Manager, Vault)
```

---

### 4. Database Management

```bash
# Backup tự động hàng ngày (cron job)
# /etc/cron.d/db-backup
0 2 * * * postgres pg_dump posapp_prod | gzip > /backups/posapp_$(date +\%Y\%m\%d).sql.gz

# Giữ 30 ngày backup
find /backups -name "*.sql.gz" -mtime +30 -delete

# Upload backup lên S3
aws s3 cp /backups/posapp_$(date +%Y%m%d).sql.gz s3://backup-bucket/database/

# Test restore định kỳ (quan trọng!)
# 1. Tạo DB test
createdb posapp_test
# 2. Restore
gunzip -c /backups/posapp_20240101.sql.gz | psql posapp_test
# 3. Verify: check số lượng records trong bảng quan trọng
psql posapp_test -c "SELECT COUNT(*) FROM orders;"
```

---

### 5. Monitoring & Alerting

**Setup monitoring stack:**

```yaml
# Prometheus + Grafana + Alertmanager
# Metrics cần monitor:
  - CPU usage
  - Memory usage
  - Disk space
  - Network I/O
  - Request rate (req/s)
  - Error rate (%)
  - Response time (p50, p95, p99)
  - Database connection pool
  - Queue length

# Alert rules:
  - CPU > 80% trong 5 phút → Alert
  - Memory > 85% → Alert
  - Disk > 90% → Alert NGAY
  - Error rate > 5% → Alert
  - Response time p95 > 3s → Alert
  - Service down → Alert NGAY
```

**Setup Sentry cho error tracking:**
```javascript
// Backend
import * as Sentry from '@sentry/node';
Sentry.init({
  dsn: process.env.SENTRY_DSN,
  environment: process.env.NODE_ENV,
  tracesSampleRate: 0.1,  // Sample 10% requests
});

// Mỗi error tự động được capture và notify qua Slack/email
```

---

### 6. Deployment procedure

**Zero-downtime deployment:**

```bash
# Blue-Green Deployment (đơn giản)
# Hiện tại: Blue environment đang chạy
# 1. Deploy code mới vào Green environment
docker-compose -f docker-compose.green.yml up -d

# 2. Chạy health check
curl https://green.posapp.internal/health
# → {"status": "ok", "version": "1.5.0"}

# 3. Nếu OK → Switch traffic từ Blue sang Green
nginx -s reload  # Cập nhật config Nginx trỏ sang Green

# 4. Nếu có vấn đề → Switch lại Blue (rollback tức thì)
```

---

### 7. Incident Response

**Khi có sự cố Production:**

```
Mức độ P1 (Hệ thống down):
  T+0: DevOps nhận alert
  T+5: Thông báo cho PM, Tech Lead
  T+15: Chẩn đoán nguyên nhân
  T+30: Rollback hoặc hotfix
  T+60: Hệ thống back online
  T+120: Viết Incident Report

Checklist debug:
  □ Kiểm tra logs: journalctl -u posapp --since "10 minutes ago"
  □ Kiểm tra resource: top, df -h, free -h
  □ Kiểm tra database connections
  □ Kiểm tra external service (MISA, VNPay)
  □ Xem recent deployments
  □ Xem recent code changes
```

---

## Tài liệu DevOps phụ trách

| Tài liệu | Nội dung |
|----------|----------|
| Infrastructure Architecture | Sơ đồ toàn bộ hạ tầng |
| Deployment Guide | Hướng dẫn deploy step by step |
| Runbook | Xử lý sự cố thường gặp |
| Disaster Recovery Plan | Phương án khôi phục khi thảm họa |
| Security Checklist | Checklist bảo mật |
| Backup & Restore Guide | Hướng dẫn backup và restore |

---

## Kỹ năng cần có

```
Infrastructure:
  - Linux administration
  - Docker, Docker Compose
  - Kubernetes (nếu dự án lớn)
  - Cloud (AWS / GCP / Azure)
  - Networking (DNS, SSL, Firewall, Load Balancer)

CI/CD:
  - GitLab CI / GitHub Actions / Jenkins
  - Shell scripting
  - Ansible / Terraform (IaC)

Monitoring:
  - Prometheus, Grafana
  - ELK Stack
  - Sentry
  - Alerting setup

Database:
  - PostgreSQL administration
  - Backup và restore
  - Performance tuning
```
