# Công cụ Kiểm thử (Testing Tools)

Dùng bởi: **QA Engineer, Developer**

---

## 1. TestRail – Quản lý Test Case

**Website:** https://www.testrail.com  
**Giá:** Từ $38/tháng (5 người)  
**Dùng khi:** Dự án lớn, cần quản lý test case chuyên nghiệp

### Những gì TestRail làm được
```
Test Management:
  - Tổ chức test case theo module, suite
  - Version test case
  - Import/export Excel

Test Execution:
  - Assign test case cho QA
  - Ghi kết quả pass/fail/block
  - Đính kèm screenshot/video

Reporting:
  - Test progress report
  - Coverage report
  - Milestone report

Tích hợp:
  - Jira (link bug trực tiếp)
  - GitHub/GitLab
  - Selenium, Cypress
```

### Thay thế miễn phí
```
Zephyr Scale (Jira plugin) → Nếu đã dùng Jira
Xray (Jira plugin) → Tương tự Zephyr
Google Sheets → Dự án nhỏ, không cần tool chuyên dụng
Notion database → Linh hoạt, miễn phí
```

---

## 2. Cypress – Automated E2E Testing (Frontend)

**Website:** https://www.cypress.io  
**Giá:** Miễn phí (open source), Cypress Cloud từ $67/tháng  
**Dùng khi:** Tự động hóa test giao diện web

### Ví dụ test case tạo đơn hàng
```javascript
// cypress/e2e/order/create-order.cy.js
describe('Tạo đơn hàng', () => {
  beforeEach(() => {
    // Login trước mỗi test
    cy.login('cashier@test.com', 'Password123');
    cy.visit('/pos');
  });

  it('Tạo đơn thành công với 1 sản phẩm', () => {
    // Tìm và thêm sản phẩm
    cy.get('[data-testid="product-search"]').type('Bánh mì');
    cy.get('[data-testid="product-item"]').first().click();
    
    // Kiểm tra giỏ hàng
    cy.get('[data-testid="cart-total"]').should('contain', '10,000');
    
    // Thanh toán
    cy.get('[data-testid="payment-cash"]').click();
    cy.get('[data-testid="btn-checkout"]').click();
    cy.get('[data-testid="btn-confirm"]').click();
    
    // Kiểm tra kết quả
    cy.get('[data-testid="success-message"]')
      .should('be.visible')
      .and('contain', 'Đơn hàng đã được tạo');
    
    cy.get('[data-testid="order-code"]').should('exist');
  });

  it('Không cho tạo đơn khi giỏ hàng trống', () => {
    cy.get('[data-testid="btn-checkout"]').should('be.disabled');
  });
});
```

### Playwright – Cypress alternative mạnh hơn
```javascript
// tests/order.spec.ts
import { test, expect } from '@playwright/test';

test('tạo đơn hàng thành công', async ({ page }) => {
  await page.goto('/pos');
  await page.fill('[data-testid="product-search"]', 'Bánh mì');
  await page.click('[data-testid="product-item"]:first-child');
  
  await expect(page.locator('[data-testid="cart-total"]')).toContainText('10,000');
  
  await page.click('[data-testid="payment-cash"]');
  await page.click('[data-testid="btn-checkout"]');
  await page.click('[data-testid="btn-confirm"]');
  
  await expect(page.locator('[data-testid="success-message"]')).toBeVisible();
});
```

**Playwright vs Cypress:**
| | Cypress | Playwright |
|--|---------|------------|
| Browser | Chrome, Firefox, Edge | Chrome, Firefox, Edge, Safari |
| Speed | Trung bình | Nhanh hơn |
| API testing | Có | Có |
| Mobile testing | Giới hạn | Tốt hơn |
| Community | Lớn | Đang tăng |

---

## 3. Jest / Vitest – Unit Testing

**Jest:** https://jestjs.io (Node.js, React)  
**Vitest:** https://vitest.dev (Vite projects, nhanh hơn)  
**Giá:** Miễn phí

### Unit test ví dụ (Business Logic)
```javascript
// tests/services/order.service.test.js
import { OrderService } from '../src/services/order.service';

describe('OrderService', () => {
  describe('calculateTotal', () => {
    it('tính đúng tổng tiền không có discount', () => {
      const items = [
        { price: 10000, quantity: 2 },
        { price: 5000, quantity: 1 },
      ];
      expect(OrderService.calculateTotal(items, 0)).toBe(25000);
    });

    it('tính đúng tổng tiền với voucher giảm %', () => {
      const items = [{ price: 100000, quantity: 1 }];
      const voucher = { type: 'percent', value: 10 };
      expect(OrderService.calculateTotal(items, voucher)).toBe(90000);
    });

    it('không cho tổng tiền âm', () => {
      const items = [{ price: 10000, quantity: 1 }];
      const voucher = { type: 'fixed', value: 50000 }; // Giảm nhiều hơn tổng
      expect(OrderService.calculateTotal(items, voucher)).toBe(0);
    });
  });
});
```

### Coverage report
```bash
npm test -- --coverage

# Output:
# File              | % Stmts | % Branch | % Funcs | % Lines
# OrderService      |    92   |    87    |   100   |   91
# ProductService    |    88   |    75    |    95   |   87

# Target coverage: > 80% cho business logic
```

---

## 4. k6 / Artillery – Performance Testing

**k6 Website:** https://k6.io  
**Giá:** Miễn phí (open source), k6 Cloud từ $29/tháng

### k6 script test load
```javascript
// load-test.js
import http from 'k6/http';
import { check, sleep } from 'k6';
import { Rate } from 'k6/metrics';

const errorRate = new Rate('errors');

export const options = {
  stages: [
    { duration: '1m', target: 20 },   // Ramp up to 20 users
    { duration: '3m', target: 20 },   // Stay at 20 users
    { duration: '1m', target: 50 },   // Spike to 50 users
    { duration: '2m', target: 50 },   // Stay at 50
    { duration: '1m', target: 0 },    // Ramp down
  ],
  thresholds: {
    http_req_duration: ['p(95)<2000'],  // 95% dưới 2 giây
    errors: ['rate<0.05'],              // Error rate < 5%
  },
};

export default function () {
  const params = {
    headers: {
      'Authorization': `Bearer ${__ENV.ACCESS_TOKEN}`,
      'Content-Type': 'application/json',
    },
  };

  // Test API lấy danh sách đơn hàng
  const res = http.get(`${__ENV.BASE_URL}/api/v1/orders`, params);
  
  const success = check(res, {
    'status 200': (r) => r.status === 200,
    'response < 2s': (r) => r.timings.duration < 2000,
    'has data': (r) => JSON.parse(r.body).data !== undefined,
  });

  errorRate.add(!success);
  sleep(1);
}
```

```bash
# Chạy:
k6 run --env BASE_URL=https://staging.posapp.com --env ACCESS_TOKEN=xxx load-test.js
```

---

## 5. OWASP ZAP – Security Testing

**Website:** https://owasp.org/www-project-zap  
**Giá:** Miễn phí  
**Dùng khi:** Scan bảo mật trước khi go-live

### Những gì ZAP kiểm tra
```
Tự động phát hiện:
  - SQL Injection
  - Cross-Site Scripting (XSS)
  - Cross-Site Request Forgery (CSRF)
  - Broken Authentication
  - Sensitive Data Exposure
  - Security Misconfiguration
  - Broken Access Control
```

### Checklist bảo mật cơ bản cho QA
```
Authentication:
  □ Brute force: thử login sai 20 lần → có bị block không?
  □ Token hết hạn: gọi API với token cũ → 401 không?
  □ HTTPS: thử HTTP → có redirect không?

Authorization:
  □ Nhân viên A xem đơn hàng của nhân viên B được không?
  □ User thường gọi API admin → 403 không?
  □ Thay đổi ID trong URL để xem dữ liệu người khác?

Input Validation:
  □ Thử nhập <script>alert(1)</script> vào ô text
  □ Thử nhập SQL: ' OR 1=1 --
  □ Thử upload file .php, .exe

Data:
  □ Response có lộ thông tin nhạy cảm không? (password hash, internal keys)
  □ Error message có lộ stack trace không?
```

---

## 6. BrowserStack – Cross-Browser Testing

**Website:** https://www.browserstack.com  
**Giá:** Từ $29/tháng  
**Dùng khi:** Test trên nhiều browser/OS/thiết bị thực tế không có sẵn

### Thay thế miễn phí
```
LambdaTest      → Tương tự BrowserStack, có free tier
Sauce Labs      → CI/CD integration tốt
Local emulator  → Android Studio, Xcode simulator (miễn phí nhưng giả lập)
```

---

## 7. Allure Report – Test Report đẹp

**Website:** https://allurereport.org  
**Giá:** Miễn phí  
**Dùng khi:** Tạo báo cáo test chi tiết, dễ đọc cho PM/khách hàng

```bash
# Tích hợp với Jest
npm install --save-dev jest-allure2-reporter

# Output: HTML report với biểu đồ, chi tiết từng test case
```

---

## Tổng hợp – Dùng công cụ nào cho dự án nào

| Quy mô | Unit Test | E2E Test | API Test | Performance | Test Management |
|--------|-----------|----------|----------|-------------|----------------|
| Nhỏ | Jest | Không bắt buộc | Postman | Không bắt buộc | Google Sheet |
| Vừa | Jest | Cypress | Postman | k6 (trước go-live) | Jira + Zephyr |
| Lớn | Jest + Coverage | Playwright | Postman + Newman | k6 + Grafana | TestRail |
