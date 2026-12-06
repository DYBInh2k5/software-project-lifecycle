# Quản lý Technical Debt

Technical debt là code/kiến trúc không tối ưu được tích lũy theo thời gian vì áp lực deadline, thiếu kiến thức, hoặc quyết định đúng lúc đó nhưng sai về lâu dài. Không quản lý = nợ tích lũy đến khi hệ thống khó maintain.

---

## Phân loại Technical Debt

```
Loại 1 – Deliberate (Cố ý):
  "Tôi biết cách này không tốt nhưng deadline gấp, làm tạm đi."
  → Phải log ngay, có kế hoạch trả

Loại 2 – Accidental (Vô ý):
  "Lúc làm không biết có cách tốt hơn."
  → Phát hiện qua review / refactor

Loại 3 – Outdated (Lỗi thời):
  "Lúc làm đúng, giờ có cách tốt hơn / library update breaking change."
  → Phát hiện qua upgrade dependency

Loại 4 – Bit rot (Mục ruỗng dần):
  "Không ai sửa, không ai hiểu, cũng không ai dám đụng vào."
  → Nguy hiểm nhất
```

---

## Quy trình Log Technical Debt

**Mỗi khi Dev phát hiện hoặc tạo ra technical debt:**

```
Tạo task trên Jira với label "tech-debt":
  Title: [TD] Mô tả ngắn gọn
  
  Description:
    Vấn đề hiện tại:
      [Mô tả code/kiến trúc đang có vấn đề gì]
    
    Vị trí:
      [File/module/component cụ thể]
    
    Lý do tạo ra:
      [Tại sao lại thế này - deadline? thiếu kiến thức?]
    
    Rủi ro nếu không xử lý:
      [Performance? Maintainability? Security?]
    
    Giải pháp đề xuất:
      [Cách xử lý đúng]
    
    Effort ước tính:
      [S/M/L hoặc số ngày]

  Priority:
    High:   Ảnh hưởng performance/security nghiêm trọng
    Medium: Làm chậm development tương lai
    Low:    Code smell, không ảnh hưởng ngay
```

---

## Quy tắc "Boy Scout Rule"

> "Luôn để code sạch hơn khi bạn rời đi so với lúc bạn đến."

```
Mỗi khi Dev làm việc trong 1 file:
  → Nếu thấy code xấu nhưng không liên quan task hiện tại
  → Fix nhỏ luôn (đổi tên biến, extract function, thêm comment)
  → Không cần task riêng cho những cải thiện nhỏ < 15 phút
  → Những cải thiện lớn hơn → tạo tech-debt task

Giới hạn: Boy Scout fix không được làm thay đổi behavior
  → Chỉ refactor, không thêm logic mới
  → Phải có test trước khi refactor
```

---

## Lên kế hoạch trả Technical Debt

**Tech Lead + PM quyết định allocation:**

```
Tỷ lệ phổ biến:
  70% Feature development
  20% Bug fixes
  10% Technical debt

Khi hệ thống đã ổn định (không nhiều bug mới):
  60% Feature development
  10% Bug fixes
  30% Technical debt

Quy tắc: Không để tech-debt priority High tồn đọng > 2 sprint
```

**Sprint Planning: cách đưa tech-debt vào sprint**
```
Option 1 – Dedicated Sprint (1-2 lần/quý):
  → 1 sprint chỉ làm tech-debt + bug fix
  → Không có feature mới
  → Phải thuyết phục khách hàng thấy giá trị

Option 2 – Blended (phổ biến hơn):
  → Mỗi sprint có 1-2 tech-debt tasks
  → Chạy song song với feature
  → Dễ chấp nhận hơn với khách hàng

Option 3 – Opportunistic:
  → Khi đang làm feature X, nếu liên quan module Y có tech-debt
  → Fix luôn trong cùng task
  → Phải báo PM để adjust estimate
```

---

## Tech Debt Dashboard (theo dõi)

**Tech Lead cập nhật hàng sprint:**

```
Tổng tech-debt tasks: [X]
  High priority:   [N] tasks
  Medium priority: [N] tasks
  Low priority:    [N] tasks

Trả trong sprint vừa rồi: [N] tasks
Phát sinh mới: [N] tasks
Net change: [+N / -N]

Top 3 tech-debt cần xử lý gấp:
  1. [Tên] – Risk: [High] – Estimate: [X ngày]
  2. [Tên] – Risk: [Medium] – Estimate: [X ngày]
  3. [Tên] – Risk: [Medium] – Estimate: [X ngày]
```

---

## Dấu hiệu technical debt đang nguy hiểm

```
⚠️ Dev nói "tôi sợ đụng vào module X" → Module không ai dám sửa
⚠️ Fix 1 bug → sinh ra 3 bug khác → Coupling quá cao
⚠️ Thêm 1 feature nhỏ mất 2 tuần → Architecture không còn linh hoạt
⚠️ Không ai trong team hiểu rõ toàn bộ codebase → Bus factor = 1
⚠️ Test coverage = 0%, không dám refactor vì sợ break → Vòng tròn tử thần

Khi đến mức này: Cần dedicated refactoring sprint, không thể "blended" nữa.
```
