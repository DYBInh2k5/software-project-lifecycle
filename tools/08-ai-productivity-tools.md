# Công cụ AI hỗ trợ năng suất (AI Productivity Tools)

Dùng bởi: **Mọi vai trò** – tùy theo nhu cầu

---

## 1. GitHub Copilot – AI viết code

**Website:** https://github.com/features/copilot  
**Giá:** $10/tháng (cá nhân), $19/người/tháng (business)  
**Dùng khi:** Dev muốn viết code nhanh hơn

### Copilot làm được gì
```
Autocomplete code:
  → Gõ tên hàm → Copilot gợi ý toàn bộ implementation
  → Gõ comment → Copilot viết code theo mô tả

Viết unit test:
  → Copilot tự generate test case từ code có sẵn

Giải thích code:
  → Chọn đoạn code → hỏi "Explain this"

Refactor:
  → "Make this function more readable"
  → "Convert this to async/await"

Viết SQL query:
  → "Write a query to get top 10 best-selling products this month"
```

### Dùng Copilot hiệu quả
```
✓ Luôn review code Copilot generate (không accept mù quáng)
✓ Dùng để viết boilerplate, test, SQL
✓ Hỏi khi không nhớ syntax
✓ Dùng Copilot Chat để hỏi về code

✗ Không dùng cho logic nhạy cảm (payment, auth) mà không hiểu rõ
✗ Không paste code production vào Copilot nếu có sensitive data
```

---

## 2. ChatGPT / Claude – AI tổng quát

**ChatGPT:** https://chat.openai.com (GPT-4o)  
**Claude:** https://claude.ai (Anthropic)  
**Giá:** Miễn phí (giới hạn), từ $20/tháng

### Dùng trong từng vai trò

**PM dùng:**
```
"Viết Weekly Status Report cho dự án POS, tuần này hoàn thành module Product và Order, 
đang gặp vấn đề API MISA chưa nhận tài liệu"

"Phân tích rủi ro cho dự án triển khai phần mềm 6 tháng, team 8 người"

"Giúp tôi soạn email thông báo delay tiến độ 1 tuần cho khách hàng một cách chuyên nghiệp"
```

**BA dùng:**
```
"Từ yêu cầu này, giúp tôi viết User Story và Acceptance Criteria:
[Paste yêu cầu từ khách hàng]"

"Xem xét tài liệu SRS này và chỉ ra những điểm còn mơ hồ:
[Paste SRS]"

"Giúp tôi vẽ Activity Diagram bằng PlantUML cho quy trình bán hàng này:
[Mô tả quy trình]"
```

**Developer dùng:**
```
"Tôi đang viết API tạo đơn hàng bằng Node.js + PostgreSQL. 
Review đoạn code này và chỉ ra vấn đề:
[Paste code]"

"Giải thích lỗi này và cách fix:
[Paste error message + stack trace]"

"Viết unit test Jest cho hàm calculateDiscount này:
[Paste function]"

"Tôi cần query PostgreSQL để lấy top 10 sản phẩm bán chạy tháng này, 
database có bảng orders, order_items, products"
```

**QA dùng:**
```
"Từ chức năng này, generate danh sách test case bao gồm cả edge cases:
[Paste mô tả chức năng]"

"Giúp tôi viết bug report chi tiết từ thông tin sau:
[Paste mô tả lỗi sơ bộ]"
```

**Designer dùng:**
```
"Gợi ý color palette cho ứng dụng POS bán lẻ, cần chuyên nghiệp, dễ nhìn trong môi trường sáng"

"Viết copy cho màn hình empty state khi không có đơn hàng nào"

"Phân tích UX của màn hình này và gợi ý cải thiện:
[Mô tả / paste Figma link]"
```

---

## 3. Cursor – AI Code Editor (Copilot nâng cao)

**Website:** https://cursor.sh  
**Giá:** Miễn phí (giới hạn), $20/tháng  
**Dùng khi:** Dev muốn trải nghiệm AI coding mạnh hơn Copilot

### Điểm khác biệt so với Copilot
```
+ Hiểu toàn bộ codebase (không chỉ file đang mở)
+ Chat với context cả project
+ Có thể sửa nhiều file cùng lúc theo yêu cầu
+ Tự động detect và fix lỗi
+ "Composer": Viết tính năng mới từ mô tả ngôn ngữ tự nhiên

Ví dụ:
  "Add pagination to the products list API endpoint,
   following the same pattern as the orders endpoint"
  → Cursor tự sửa controller, service, và cả test
```

---

## 4. Notion AI – AI trong tài liệu

**Website:** https://notion.so/product/ai  
**Giá:** $8/người/tháng (thêm vào Notion)  
**Dùng khi:** Team dùng Notion, muốn AI hỗ trợ viết tài liệu

```
Tính năng:
  → Tóm tắt tài liệu dài
  → Cải thiện văn bản
  → Translate sang tiếng Anh
  → Generate action items từ meeting notes
  → Fill in template tự động
```

---

## 5. Grammarly – Kiểm tra văn bản tiếng Anh

**Website:** https://grammarly.com  
**Giá:** Miễn phí (cơ bản), từ $12/tháng (Advanced)  
**Dùng khi:** Viết tài liệu, email, comment code bằng tiếng Anh

---

## 6. Loom AI – Tóm tắt video tự động

**Website:** https://loom.com  
**Dùng khi:** Ghi màn hình xong → Loom AI tự tóm tắt nội dung, tạo transcript

---

## Nguyên tắc dùng AI trong dự án phần mềm

```
✓ AI là công cụ hỗ trợ, không phải người ra quyết định
✓ Luôn review output của AI trước khi dùng
✓ Không paste thông tin bảo mật (password, API key, PII data) vào AI
✓ Không để AI viết toàn bộ code mà không hiểu
✓ Dùng AI để draft nhanh, con người hoàn thiện

Những việc AI làm tốt:
  → Viết boilerplate code
  → Generate test cases
  → Draft tài liệu, email
  → Giải thích error messages
  → Tìm bug tiềm ẩn
  → Translate / cải thiện văn bản

Những việc AI làm chưa tốt:
  → Quyết định kiến trúc hệ thống phức tạp
  → Hiểu business context đặc thù
  → Debug lỗi phức tạp liên quan state runtime
  → Đảm bảo code production-ready 100%
```
