# Vai trò: Stakeholder / Client / End-user

## Tổng quan
**Stakeholder** là bất kỳ cá nhân hoặc tổ chức nào **bị ảnh hưởng bởi dự án hoặc có quyền tác động đến dự án** (Khách hàng trả tiền, Ban Giám Đốc, Trưởng phòng nghiệp vụ, Người dùng cuối). Hiểu rõ cách làm việc với Stakeholder giúp team tránh được tình trạng *"code xong đúng yêu cầu nhưng khách hàng không dùng"*.

---

## Stakeholder tham gia ở giai đoạn nào?

| Giai đoạn | Việc Stakeholder làm |
|-----------|----------------------|
| Sales & Requirement | Nêu bài toán kinh doanh, ngân sách kỳ vọng và thời hạn mong muốn |
| Business Analysis | Tham gia phỏng vấn/workshop với BA, duyệt tài liệu BRD/SRS |
| System Design | Duyệt giao diện UI/UX (Prototype trên Figma) |
| UAT | **Chủ lực** – trực tiếp dùng thử trên môi trường UAT và ký nghiệm thu |
| Maintenance | Đưa ra phản hồi thực tế sau khi vận hành và đề xuất nâng cấp |

---

## Cách làm việc hiệu quả với Stakeholder

### 1. Quản lý kỳ vọng (Expectation Management)
- **Không hứa suông:** Mọi thay đổi về tính năng đều tác động đến **Thời gian (Time)** hoặc **Chi phí (Cost)**.
- **Minh bạch sớm:** Nếu có nguy cơ trễ deadline, báo cho Stakeholder ngay khi phát hiện kèm phương án xử lý (cắt bớt tính năng phụ hoặc dời lịch), tuyệt đối không giấu đến sát ngày giao mới báo.

### 2. Xử lý khi Stakeholder đổi ý giữa chừng (Scope Creep)
- Không từ chối thẳng thừng, cũng không tự ý làm miễn phí.
- Ghi nhận yêu cầu vào **Change Request (CR)**, đánh giá tác động (mất thêm bao nhiêu ngày, chi phí bao nhiêu) để Stakeholder tự chọn: *Làm ngay (tăng phí/dời lịch)* hay *Đưa vào Phase 2*.

### 3. Nói bằng ngôn ngữ giá trị, không nói ngôn ngữ kỹ thuật
- Thay vì nói: *"Team đang refactor lại database index để giảm query time"*, hãy nói: *"Team đang tối ưu hệ thống để trang báo cáo tải nhanh gấp 3 lần cho anh/chị"*.
