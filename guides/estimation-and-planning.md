# Hướng dẫn: Estimation & Planning (Ước lượng công việc)

## 1. Tại sao ước lượng phần mềm hay bị sai?
- Quên tính thời gian: **Review code, sửa bug, viết test, họp hành, deploy**.
- Yêu cầu từ BA/PO chưa rõ ràng nhưng Dev vẫn đoán đại.
- Hiệu ứng lạc quan: Chỉ tính trường hợp mọi thứ suôn sẻ (Happy path).

---

## 2. Các phương pháp ước lượng phổ biến

### Story Points (Dùng trong Scrum)
- Đo **độ phức tạp + rủi ro + công sức** (tương đối), **không đo bằng giờ**.
- Thường dùng dãy **Fibonacci**: `1, 2, 3, 5, 8, 13, 21`.
  - `1–2`: Việc nhỏ, rõ ràng, làm nhanh.
  - `3–5`: Việc trung bình, có vài logic cần xử lý.
  - `8`: Việc lớn, nên cân nhắc tách nhỏ.
  - `13+`: Quá lớn hoặc quá mơ hồ → **Bắt buộc tách nhỏ** trước khi đưa vào Sprint.

### Planning Poker
- Cả team (Dev, QA) cùng giơ thẻ điểm bí mật cho 1 User Story.
- Nếu người chọn `2` và người chọn `8`, cả hai giải thích lý do → thường người chọn `8` đã nhìn ra một rủi ro ẩn mà người chọn `2` bỏ sót.

### T-Shirt Sizing (Dùng khi lập Roadmap dài hạn)
- Phân loại nhanh ở mức Epic: **S** (Nhỏ), **M** (Vừa), **L** (Lớn), **XL** (Rất lớn).

---

## 3. Công thức thực tế khi ước lượng theo Giờ/Ngày (Man-day)
Nếu làm dự án Outsource cần báo giá theo ngày công:
- **1 ngày làm việc thực tế (Effective time)** của Dev chỉ khoảng **5–6 giờ code** (2–3 giờ còn lại dành cho họp, review, hỗ trợ đồng đội).
- Luôn cộng thêm **Buffer (Dự phòng rủi ro)** từ **15% – 25%** tùy mức độ rõ ràng của yêu cầu.
