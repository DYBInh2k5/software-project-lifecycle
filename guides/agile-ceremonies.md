# Hướng dẫn chạy Agile Ceremonies

Mỗi ceremony dưới đây có: **ai tham gia, thời gian, cách mở đầu, câu hỏi dẫn dắt, cách kết thúc, và dấu hiệu ceremony đang thất bại.**

---

## 1. Sprint Planning

**Mục tiêu:** Chọn task cho sprint sắp tới, chia nhỏ và phân công.  
**Thời gian:** 2 giờ cho sprint 2 tuần (tỷ lệ: 1 giờ / 1 tuần sprint).  
**Người tham gia:** PM/Scrum Master, toàn đội dev, BA, QA. Khách hàng không bắt buộc.

### Checklist chuẩn bị (PM làm trước 1 ngày)
```
□ Backlog đã được prioritize (item quan trọng nhất ở trên đầu)
□ Mỗi item trong backlog đã có acceptance criteria rõ ràng
□ Item nào chưa rõ → làm rõ với BA trước, không để vào buổi này
□ Velocity sprint trước đã tính (bao nhiêu story points hoàn thành)
□ Capacity sprint này đã tính (ai nghỉ ngày nào, holiday không)
```

### Kịch bản chạy buổi họp

**Phần 1 – What (30 phút): Chọn task**
```
PM mở đầu:
  "Sprint này chúng ta có [X] ngày, velocity trung bình [Y] points.
   Target sprint này là hoàn thành [milestone/goal cụ thể]."

Đi từng item backlog từ trên xuống:
  1. BA giải thích item (1–2 phút)
  2. Team hỏi nếu chưa rõ
  3. Team đồng ý → kéo vào sprint
  4. Dừng khi đã đủ capacity

Nếu team bất đồng về mức độ phức tạp:
  → Dùng Planning Poker (mỗi người estimate riêng, lật cùng lúc)
  → Người estimate cao nhất và thấp nhất giải thích lý do
  → Thống nhất lại
```

**Phần 2 – How (90 phút): Chia task kỹ thuật**
```
Với mỗi story đã chọn:
  → Dev chia thành technical tasks cụ thể
  → Mỗi task ≤ 1 ngày (nếu lớn hơn → chia tiếp)
  → Tự phân công hoặc PM phân công

Câu hỏi Tech Lead hỏi:
  "Task này có dependency với task khác không?"
  "Cần làm gì trước để task này có thể bắt đầu?"
  "Có rủi ro kỹ thuật nào cần spike (research) trước không?"
```

**Kết thúc:**
```
PM tóm tắt:
  "Sprint goal: [1 câu mô tả mục tiêu]
   Đã chọn [X] stories / [Y] points
   Người phụ trách từng task đã rõ
   Sprint bắt đầu [date], kết thúc [date], demo ngày [date]"
```

### Dấu hiệu buổi đang thất bại
```
⚠️ Mọi người im lặng, chỉ PM nói → Hỏi trực tiếp từng người
⚠️ Thảo luận kỹ thuật quá sâu → "Park" vào parking lot, giải quyết sau
⚠️ Task quá lớn, không estimate được → Cần spike hoặc chia nhỏ hơn
⚠️ Chạy quá 2 giờ → Cắt bớt scope, chỉ plan đủ capacity
```

---

## 2. Daily Standup

**Mục tiêu:** Đồng bộ tiến độ, phát hiện blocker sớm.  
**Thời gian:** Đúng 15 phút. Không một giây nào hơn.  
**Người tham gia:** Toàn đội. PM/Scrum Master dẫn.  
**Hình thức:** Đứng (vì vậy mới gọi là standup) — không ngồi, tránh sa đà.

### 3 câu hỏi mỗi người trả lời
```
1. Hôm qua tôi đã làm gì? (đã hoàn thành gì)
2. Hôm nay tôi sẽ làm gì?
3. Tôi đang bị chặn bởi vấn đề gì không?
```

### Quy tắc cứng
```
✓ Mỗi người nói ≤ 2 phút
✓ Nói về task, không giải thích chi tiết kỹ thuật
✓ Blocker → ghi lại, giải quyết SAU standup với người liên quan
✓ Nếu ai vắng → báo trước qua Slack
✗ Không report lên sếp, report cho team
✗ Không giải quyết vấn đề trong standup
✗ Không đợi người muộn quá 2 phút
```

### PM ghi lại trong standup
```
Sau standup, PM update Jira:
  → Task nào move sang In Progress / Done
  → Blocker nào cần resolve hôm nay
  → Ai đang at risk (task chậm hơn kế hoạch)
```

### Dấu hiệu standup đang vô nghĩa
```
⚠️ Mọi người nói "hôm qua tôi làm X, hôm nay tôi tiếp tục làm X" → Không có insight gì
⚠️ Standup kéo dài 45 phút → Đang họp kỹ thuật, không phải standup
⚠️ Mọi người check điện thoại → Không ai thấy giá trị
⚠️ PM là người duy nhất nói → Phải để team tự nói với nhau
```

---

## 3. Sprint Review (Demo)

**Mục tiêu:** Trình bày tính năng đã hoàn thành cho khách hàng, lấy feedback thực tế.  
**Thời gian:** 1–2 giờ cho sprint 2 tuần.  
**Người tham gia:** Toàn đội + khách hàng (bắt buộc).

### Checklist chuẩn bị (1 ngày trước)
```
□ Danh sách story hoàn thành trong sprint
□ Demo environment (staging) đang hoạt động, có data sạch
□ Ai demo từng story đã phân công (Dev hoặc BA demo, không phải PM)
□ Story nào chưa xong → thành thật báo, không demo dở
□ Câu hỏi dự kiến từ khách hàng → chuẩn bị câu trả lời
```

### Kịch bản buổi demo

```
PM mở đầu (5 phút):
  "Sprint [X] mục tiêu là [goal]. Chúng ta hoàn thành [Y/Z stories].
   Hôm nay sẽ demo [danh sách]. [Nếu có story chưa xong → nêu lý do ngắn gọn]."

Demo từng story (theo kịch bản thực tế, không theo technical flow):
  BAD:  "Đây là API endpoint GET /products..."
  GOOD: "Nhân viên bán hàng vào màn hình POS, tìm sản phẩm bằng barcode,
         hệ thống hiển thị kết quả trong 0.3 giây, nhân viên thêm vào giỏ..."

Sau mỗi story:
  "Anh/chị có câu hỏi hoặc feedback gì không?"

PM kết thúc (10 phút):
  "Sprint tiếp theo chúng ta sẽ làm [preview backlog top items].
   Có ưu tiên nào anh/chị muốn điều chỉnh không?"
```

### Quy tắc demo
```
✓ Demo trên môi trường staging, không phải localhost
✓ Dùng data thực tế / gần thực tế
✓ Demo theo user journey, không theo technical layers
✓ Nếu khách hàng thấy vấn đề → ghi nhận, KHÔNG defend ngay
✓ Feedback mới → ghi vào backlog, đánh giá priority sau

✗ Không demo tính năng chưa pass QA
✗ Không để PM demo tất cả — người xây phải demo
```

---

## 4. Sprint Retrospective

**Mục tiêu:** Cải tiến cách làm việc của team, không phải sản phẩm.  
**Thời gian:** 1 giờ cho sprint 2 tuần.  
**Người tham gia:** Toàn đội nội bộ. **Không có khách hàng.**

### Format "Start, Stop, Continue"

```
PM mở đầu (2 phút):
  "Retro là safe space. Mục tiêu là cải thiện cách chúng ta làm việc.
   Không có câu trả lời sai. Mọi ý kiến đều được tôn trọng."

Mỗi người viết sticky note (5 phút im lặng):
  🟢 Continue: Điều gì đang làm tốt, cần giữ lại
  🔴 Stop:     Điều gì đang cản trở team, cần dừng lại
  🟡 Start:    Điều gì chưa làm mà nên thử

Group và vote (15 phút):
  → Cluster sticky note giống nhau
  → Mỗi người có 3 votes, vote vào item quan trọng nhất

Thảo luận top 3 items (30 phút):
  → "Tại sao item này quan trọng?"
  → "Chúng ta có thể làm gì cụ thể để cải thiện?"
  → Tạo action item: [Người] sẽ [làm gì] trước [ngày]

PM kết thúc (5 phút):
  Đọc lại action items từ retro trước → đã làm được chưa?
  Đọc action items mới → xác nhận owner và deadline
```

### Format khác khi team đã quen
```
4Ls:
  Liked     → Điều tôi thích sprint này
  Learned   → Điều tôi học được
  Lacked    → Điều còn thiếu
  Longed for → Điều tôi muốn có

Mad, Sad, Glad:
  Mad  → Điều gì làm tôi thất vọng
  Sad  → Điều gì làm tôi buồn
  Glad → Điều gì làm tôi vui
```

### Dấu hiệu retro không hiệu quả
```
⚠️ Toàn ý kiến tích cực, không có "Stop" nào → Tâm lý "sợ nói thật"
   → Thử anonymous voting (Miro / sticky notes ẩn tên)

⚠️ Cùng vấn đề lặp lại nhiều retro → Action items không được follow up
   → PM phải track action items như task thực sự trên Jira

⚠️ Không ai nói → PM nói trước để "phá băng", kể vấn đề mình gặp

⚠️ Retro thành buổi phàn nàn cá nhân → Redirect: "Chúng ta tập trung vào process, không phải người"
```

---

## 5. Backlog Refinement

**Mục tiêu:** Làm rõ và estimate các item chuẩn bị cho sprint tới.  
**Thời gian:** 1 giờ / tuần (giữa sprint).  
**Người tham gia:** PM, BA, Tech Lead, 1–2 Dev, QA.

### Quy trình

```
BA trình bày item sắp tới (theo thứ tự priority):
  → Mô tả user story
  → Trình bày acceptance criteria
  → Trả lời câu hỏi từ team

Team hỏi để làm rõ:
  "Cái này khi nào thì xong là xong?" (→ làm rõ acceptance criteria)
  "Có dependency với task nào chưa làm không?"
  "Design đã có chưa?"
  "Có edge case nào cần xử lý không?"

Estimate:
  → Chỉ estimate khi story đủ rõ (có acceptance criteria, có design nếu cần)
  → Dùng Planning Poker hoặc T-shirt sizing (S/M/L/XL)

Definition of Ready (DoR) — story đủ điều kiện đưa vào sprint:
  □ Acceptance criteria rõ ràng
  □ Design đã có (nếu cần)
  □ Dependencies đã xác định
  □ Đã estimate
  □ Đủ nhỏ để làm trong 1 sprint
```

---

## Tổng quan ceremonies theo sprint 2 tuần

```
Tuần 1:
  Ngày 1 (Thứ 2):  Sprint Planning (2 giờ sáng)
  Ngày 1–5:        Daily Standup (15 phút mỗi ngày 9:00)
  Ngày 4 (Thứ 5):  Backlog Refinement (1 giờ)

Tuần 2:
  Ngày 6–9:        Daily Standup (15 phút mỗi ngày 9:00)
  Ngày 10 (Thứ 6): Sprint Review / Demo (1–2 giờ sáng)
  Ngày 10 (Thứ 6): Sprint Retrospective (1 giờ chiều)
```
