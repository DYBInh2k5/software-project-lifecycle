# Hướng dẫn: Estimation & Planning (Ước lượng công việc)

Ước lượng (Estimation) là kỹ năng sống còn giúp **PM/PO lập kế hoạch chính xác** và **Dev/QA không bị ép deadline vô lý**.

---

## 1. Tại sao ước lượng phần mềm hay bị sai?
1. **Chỉ tính thời gian gõ code (Happy Path):** Quên tính thời gian *đọc hiểu code cũ, viết Unit Test, sửa bug sau khi QA test, review PR, họp hành, deploy*.
2. **Yêu cầu mơ hồ:** BA/PO chưa chốt rõ các trường hợp ngoại lệ nhưng Dev vẫn ước lượng theo cảm tính.
3. **Quên sự phụ thuộc:** Phải chờ bên thứ 3 cấp API Key hoặc chờ team khác làm xong module liên quan.

---

## 2. Các phương pháp ước lượng phổ biến

### A. Story Points (Dùng trong Scrum)
Story Points **không đo bằng giờ**, mà đo **Độ phức tạp + Rủi ro + Công sức** mang tính tương đối giữa các task với nhau.
Thường dùng dãy **Fibonacci**: `1, 2, 3, 5, 8, 13, 21`

| Điểm | Ý nghĩa thực tế | Hành động |
|------|-----------------|-----------|
| **1 – 2** | Việc nhỏ, đã làm quen tay, không có rủi ro | Làm ngay trong 0.5 – 1 ngày |
| **3 – 5** | Việc trung bình, có vài logic nghiệp vụ hoặc cần tích hợp API | Bình thường trong 1 Sprint |
| **8** | Việc lớn, nhiều logic hoặc đụng nhiều file cũ | Nên cân nhắc tách nhỏ nếu được |
| **13+** | Quá lớn hoặc còn quá mơ hồ, nhiều ẩn số | **Bắt buộc tách nhỏ** thành các Story nhỏ hơn hoặc tạo 1 task **Spike** (nghiên cứu trước 1–2 ngày) |

### B. Planning Poker (Cách chấm điểm công bằng)
1. PO/BA đọc User Story và giải đáp thắc mắc cho cả team (Dev + QA).
2. Mỗi thành viên tự chọn 1 lá bài điểm **bí mật** (tránh bị ảnh hưởng bởi người nói to nhất hoặc Tech Lead).
3. Tất cả cùng lật bài một lúc:
   - Nếu mọi người chọn giống nhau (vd: toàn `3` và `5`) → Chốt `5`.
   - Nếu người chọn `2` và người chọn `13` → Hai người giải thích lý do. Thường người chọn `13` đã nhìn ra một rủi ro kỹ thuật/nghiệp vụ ẩn mà người chọn `2` bỏ sót!

### C. T-Shirt Sizing (Dùng khi lập Roadmap dài hạn)
Khi chưa có chi tiết kỹ thuật, dùng size áo để ước lượng nhanh ở mức Epic:
- **S (Small):** ~ 1 tuần
- **M (Medium):** ~ 2–4 tuần
- **L (Large):** ~ 1–2 tháng
- **XL (Extra Large):** > 2 tháng (cần chia nhỏ thành nhiều Phase)

---

## 3. Quy tắc vàng khi ước lượng theo Giờ / Ngày (Man-day)
Dành cho dự án Outsource hoặc khi khách hàng hỏi *"Bao giờ xong?"*:
1. **1 Man-day ≠ 8 giờ code:** Mỗi ngày đi làm có họp hành, đọc tin nhắn, hỗ trợ đồng đội. Thời gian tập trung code thực tế chỉ khoảng **5 – 6 giờ/ngày**.
2. **Công thức 3 điểm (PERT):**
   $$\text{Ước lượng} = \frac{\text{Lạc quan nhất (O)} + 4 \times \text{Khả dĩ nhất (M)} + \text{Bi quan nhất (P)}}{6}$$
   *(Giúp tránh bẫy lạc quan khi báo thời gian cho sếp/khách hàng).*
3. **Luôn cộng Buffer (Dự phòng):** Cộng thêm **15% – 25%** cho rủi ro phát sinh, QA test & sửa bug.
4. **Khi bị sếp ép giảm số ngày:** Tuyệt đối **không giảm ước lượng một cách vô căn cứ**. Hãy đưa 2 lựa chọn: *"Để kịp ngày X, chúng ta có thể (1) Cắt bớt tính năng phụ A/B, hoặc (2) Bổ sung thêm người vào phần độc lập"*.
