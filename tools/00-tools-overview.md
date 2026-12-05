# Tổng quan công cụ theo vai trò & giai đoạn

---

## Theo vai trò – Dùng công cụ gì?

| Vai trò | Công cụ chính | Công cụ hỗ trợ |
|---------|--------------|---------------|
| **PM** | Jira, Confluence, MS Project | Slack, Zoom, Google Sheets |
| **BA** | Confluence, draw.io, Miro | Figma (xem), Jira, Lucidchart |
| **UI/UX Designer** | Figma, FigJam | Miro, Loom, Zeplin |
| **Tech Lead** | VS Code/IntelliJ, draw.io, dbdiagram.io | Postman, Docker, GitHub/GitLab |
| **Backend Dev** | VS Code, Postman, Docker | DBeaver, Swagger, Git |
| **Frontend Dev** | VS Code, Figma (xem), Chrome DevTools | Storybook, React DevTools |
| **Mobile Dev** | Android Studio / Xcode, Figma (xem) | Firebase, Fastlane |
| **QA** | Jira, Postman, TestRail | Cypress, k6, BrowserStack |
| **DevOps** | GitLab CI/GitHub Actions, Docker, Nginx | Prometheus, Grafana, Sentry |
| **Sales** | CRM (HubSpot/Salesforce), Email | Loom, Zoom |
| **Support** | Freshdesk/Zendesk, Jira | Loom, SQL client |

---

## Theo giai đoạn – Dùng công cụ gì?

| Giai đoạn | Công cụ |
|-----------|---------|
| **Sales** | CRM, Email, Zoom, PowerPoint |
| **Requirement Gathering** | Miro, draw.io, Confluence, Zoom |
| **Business Analysis** | Confluence, draw.io, Lucidchart, Figma (Wireframe) |
| **Planning** | Jira, Confluence, MS Project, Google Sheets |
| **Contract** | Word/Google Docs, DocuSign |
| **System Design** | Figma, draw.io, dbdiagram.io, Confluence |
| **Development** | VS Code, Git, GitHub/GitLab, Docker, Postman |
| **Testing** | Jira, Postman, Cypress, k6, TestRail |
| **UAT** | Jira, Zoom, Loom |
| **Deployment** | GitHub Actions/GitLab CI, Docker, Nginx, Certbot |
| **Handover** | Confluence, Loom, Zoom |
| **Maintenance** | Sentry, Grafana, Freshdesk, UptimeRobot |

---

## Stack công cụ theo quy mô dự án

### Dự án nhỏ (1–3 người, < 3 tháng)
```
Task: Trello hoặc Notion
Docs: Notion
Communication: Slack (free) + Zoom
Design: Figma (free)
Code: VS Code + Git + GitHub
Deploy: Vercel / Render / Railway (đơn giản)
Monitor: UptimeRobot (free)
Budget: ~$0–$30/tháng
```

### Dự án vừa (4–10 người, 3–9 tháng)
```
Task: Jira (free tier hoặc trả phí)
Docs: Confluence hoặc Notion
Communication: Slack + Zoom
Design: Figma (Starter)
Code: VS Code + Git + GitHub/GitLab
CI/CD: GitHub Actions / GitLab CI
Deploy: VPS (DigitalOcean, Linode) + Docker + Nginx
Monitor: Sentry (free) + UptimeRobot (free) + Grafana
Error tracking: Sentry
Budget: ~$100–$300/tháng
```

### Dự án lớn (10+ người, 9+ tháng)
```
Task: Jira + Confluence (trả phí)
Communication: Slack (Pro) + Zoom
Design: Figma (Professional)
Code: VS Code + IntelliJ + GitLab
CI/CD: GitLab CI hoặc GitHub Actions
Deploy: AWS/GCP/Azure + Kubernetes (hoặc Docker Swarm)
Monitor: Datadog hoặc Prometheus + Grafana + Sentry
Secrets: HashiCorp Vault hoặc AWS Secrets Manager
Test Management: TestRail hoặc Zephyr Scale
Budget: $1,000+/tháng
```

---

## File chi tiết theo nhóm

| File | Nội dung |
|------|----------|
| [01-project-management-tools.md](01-project-management-tools.md) | Jira, Confluence, Trello, Notion, MS Project, ClickUp |
| [02-communication-tools.md](02-communication-tools.md) | Slack, Teams, Zoom, Email, Loom |
| [03-design-tools.md](03-design-tools.md) | Figma, FigJam, draw.io, Miro, Zeplin |
| [04-development-tools.md](04-development-tools.md) | VS Code, Git, GitHub/GitLab, Postman, Docker, Swagger |
| [05-testing-tools.md](05-testing-tools.md) | TestRail, Cypress, Playwright, Jest, k6, OWASP ZAP |
| [06-devops-tools.md](06-devops-tools.md) | GitHub Actions, GitLab CI, Nginx, Certbot, Prometheus, Grafana, Sentry |
| [07-ba-analysis-tools.md](07-ba-analysis-tools.md) | draw.io, Miro, Lucidchart, Balsamiq, Confluence |
| [08-ai-productivity-tools.md](08-ai-productivity-tools.md) | GitHub Copilot, ChatGPT, Claude, Cursor |
